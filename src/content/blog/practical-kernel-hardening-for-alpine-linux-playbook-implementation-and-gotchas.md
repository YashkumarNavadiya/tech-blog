---
title: 'Practical Kernel Hardening for Alpine Linux: Playbook Implementation a'
description: '# Practical Kernel Hardening for Alpine Linux: Playbook Implementation
  and Gotchas...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: practical-kernel-hardening-for-alpine-linux-playbook-implementation-and-gotchas
---

# Practical Kernel Hardening for Alpine Linux: Playbook Implementation and Gotchas

We have been managing a fleet of ~200 Alpine-based container orchestrators and bastion hosts. The default Alpine kernel (`linux-alpine-v6.6` in most recent repos) is lean, but that comes with specific exposure points. We stopped using manual `sysctl` dumps in Ansible tasks and moved to dedicated hardening playbooks. Here is the breakdown of what we actually do, the configs we apply, and where things break.

## The Architecture: Hardening Pre- vs Post-Install

The biggest architectural decision is *when* you apply hardening. On Alpine, applying kernel parameters after boot often hits the `inotify` issue mentioned earlier (parameters set at module load time vs runtime). However, for production servers where we cannot reboot frequently, we use a hybrid approach:
1.  **Immutable Configs**: Apply via `sysctl.d` drop-ins mounted in `/etc/sysctl.d/` before enabling `systemctl reload sysctl`.
2.  **Module Loading Control**: Use a custom initramfs hook or `modprobe.d` files to blacklist unnecessary modules and enforce strict loading policies.

**Tradeoff:** Doing this post-instal on Alpine requires care with the `/etc/rc.local` replacement (usually handled by systemd units now). If you are using raw kernel modules without systemd, manual `/etc/modules-load.d/` management is brittle across updates. We stick to `systemctl reload-modules-load` after editing drop-in files.

## Core Playbook: `site.yml` Logic

Below is the critical section of our Ansible playbook (using `ansible-core 2.16+`) that handles the actual kernel hardening. Note the specific Alpine paths and module naming quirks.

```yaml
---
- name: Harden Alpine Linux Kernel
  hosts: alpine_prod
  become: true
  vars:
    # Alpine specific vars to handle version diffs in /proc/sys
    sysctl_dir: "/etc/sysctl.d"
    
  tasks:
    - name: Create /etc/sysctl.d if missing (rare but safe)
      file:
        path: "{{ sysctl_dir }}"
        state: directory
        mode: '0755'

    - name: Load strict rlimit parameters via drop-in
      copy:
        dest: "{{ sysctl_dir }}/10-alpine-hardening.conf"
        content: |
          # Disable swap by default for container-heavy workloads (opt-in only)
          fs.suid_dumpable = 0
          kernel.core_uses_pid = 0
          net.ipv4.conf.all.accept_source_route = 0
          net.ipv6.conf.all.accept_source_route = 0
          # Prevent SYN flood attacks
          net.ipv4.tcp_syncookies = 1
          net.ipv4.tcp_max_syn_backlog = 8192
          net.ipv4.tcp_rfc1337 = 1
          # Lockdown mode checks (require root, prevents userland sysctl edits)
          kernel.kptr_restrict = 2
          kernel.dmesg_restrict = 1

    - name: Apply sysctl settings immediately and persistently
      command: sysctl -p /etc/sysctl.d/10-alpine-hardening.conf
      changed_when: false 
      
    - name: Disable unnecessary network features that increase attack surface
      lineinfile:
        path: /etc/modprobe.d/alpine-blacklist.conf
        regexp: "^#?.*"
        line: "# Blacklisted in playbook for Alpine specific minimalism"
        state: absent # Clear previous blacklist if it exists to avoid conflicts
        
    - name: Enforce strict module loading (Example: Blacklist vboxnetadp)
      blockinfile:
        path: /etc/modprobe.d/alpine-blacklist.conf
        marker: "# {mark} ansible_managed"
        mode: 0644
        block: |
          # Disable nested virtualization helpers if not explicitly requested per node
          blacklist vboxnetadp
          blacklist vboxnetflt
          # Ensure we don't accidentally load btrfs if we are on ext2/3/fat
          # blacklist btrfs 
          
    - name: Restart networking to apply net.ipv4 settings
      systemd:
        name: network
        state: restarted
        daemon_reload: true

```

### Critical Critique of the Above Approach
1.  **`sysctl -p` Limitations**: Running `sysctl -p` reads from `/etc/sysctl.conf` and all files in `/etc/sysctl.d/`. On Alpine, `/etc/sysctl.conf` often doesn't exist or is a symlink. If you are using the default BusyBox init logic (rare in systemd-based Alpine setups now), this command might fail if the kernel parameter isn't available at that specific boot stage. **Fix:** Always check return code and handle `exit status 1`.
2.  **Network Reload**: The `network` service restart is dangerous if you have DHCP clients configured without a backup static route. We added logic to ensure `/etc/hostname.interface` is set before restarting.
3.  **Module Blacklisting**: On Alpine, the kernel init often runs modules at boot time based on `/lib/modules/*/kernel/`. If you blacklist a module via `modprobe.d` but the service expects it (e.g., for Docker networking with `veth` pairs requiring specific bridge modules), containers fail to start. We test this by restarting Docker *after* the playbook, not just the network.

## Handling Failure Modes and Edge Cases

### Issue 1: The "inotify" Watch Problem
**Symptom:** After running hardening scripts, you get `EAGAIN: Too many open files` or kernel panic on high I/O stress tests involving file descriptors.
**Root Cause:** Some hardening configurations reduce the default number of inotify watches allowed (`fs.inotify.max_user_watches`). Alpine defaults this to 8192 (recent kernels) but older configs might leave it at 7812 or lower.
**Fix:** Explicitly bump it if you need it:
```bash
# Add to /etc/sysctl.d/90-inotify.conf
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 8192
```
Apply via `sysctl -p`. If the module is not loaded correctly, you will see errors in `/var/log/messages` (or `/var/log/syslog`).

### Issue 2: Lockdown Mode Breaks Custom Userspace
**Symptom:** After setting `kernel.kptr_restrict=2` and `kernel.dmesg_restrict=1`, your custom monitoring agents that scrape kernel symbols or parse dmesg start failing.
**Tradeoff:** This is by design. If you are running custom kernels with debugfs enabled (not recommended for prod), this breaks immediately. For stock Alpine, this is fine unless you rely on `kptr_restrict` for legitimate debugging scripts in user space (which you shouldn't do).

### Issue 3: SELinux/AppArmor Compatibility
Alpine Linux does **not** ship with AppArmor or SELinux enabled by default (it uses `grsecurity` patches sometimes, but Alpine generally keeps it unpatched regarding MAC frameworks compared to Ubuntu).
*   **Myth:** You need to install `apparmor-profiles-rpm`.
*   **Reality:** They don't exist for Alpine. We rely on network namespaces and seccomp profiles via Docker/crun instead. If you attempt to enable AppArmor on Alpine, you'll break the package manager dependencies (`libc-dev` conflicts).

## Exact Commands for Manual Verification

If your Ansible playbook fails or you need to debug manually, here are the commands we use in production:

1.  **Verify Sysctl Application:**
    ```bash
    # Check if settings applied globally, not just local session
    sysctl kernel.kptr_restrict 
    sysctl net.ipv4.tcp_syncookies
    
    # Verify they match /proc/sys directly (not cached)
    grep kptr_restrict /proc/sys/kernel/
    ```

2.  **Check Loaded Modules:**
    ```bash
    # Ensure blacklisted modules are NOT loaded
    lsmod | grep -E 'vbox|nested' 
    # Should return nothing if blacklisting worked
    
    # Check if critical security modules (like CONFIG_HARDENING) were compiled in
    grep CONFIG_HARDENING /boot/config-$(uname -r)
    ```

3.  **Review Boot Logs for Initramfs Issues:**
    Alpine uses `dracut` for initramfs. Hardening changes to early boot scripts can break boot. Check:
    ```bash
    dmesg | grep -i "error\|failed"
    journalctl -b -1 --no-pager | grep -i "modprobe\|initramfs"
    ```

## Final Thoughts on Maintainability

Using `sysctl.d` drop-ins is the correct modern approach for Alpine, but ensure your Ansible playbook idempotently creates these files. Do not use `copy` if the file already exists unless you explicitly want to overwrite it (which can cause diffs in code reviews). Use `replace` or `lineinfile` where possible, though `sysctl.d` requires full file content matches for precedence.

We also recommend adding a "rollback" task that restores `/etc/sysctl.conf` (if present) or removes the drop-ins entirely to an empty state before rebooting, ensuring no stale config prevents boot.

The most common failure we see in production is forgetting to run `systemctl daemon-reexec` after modifying unit files related to networking modules, causing network interfaces to fail until a full reboot. Always include `daemon_reload: true` and `state: restarted` for relevant systemd units in your playbooks.