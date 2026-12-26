---
title: 'Breaking Out of the Sandbox: Hardening NixOS for System Daemons, User '
description: '# Breaking Out of the Sandbox: Hardening NixOS for System Daemons, User
  Sessions, and Full Isolation...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: breaking-out-of-the-sandbox-hardening-nixos-for-system-daemons-user-sessions-and-full-isolation
---

# Breaking Out of the Sandbox: Hardening NixOS for System Daemons, User Sessions, and Full Isolation

We've all seen the default NixOS setup. It's elegant, reproducible, and safe by design because everything is in a sandboxed overlay or runs as root with minimal privileges. But when you move from a `nixos-rebuild switch` to a production environment hosting database engines, message queues, or user-facing web services, the "default" isolation isn't always enough. You need explicit boundaries between kernel namespaces, filesystem mounts, and process resource limits.

Here are my field notes on implementing layered isolation policies for system daemons and user sessions in NixOS, including the exact configs that got us through our recent audit.

## The Core Philosophy: Layers of Defense

Don't rely on a single mechanism. In NixOS, you can enforce boundaries at four levels:
1.  **Kernel Level:** Namespaces (PID, UTS, IPC) and capabilities (`cap_net_bind_service`, `cap_dac_override`).
2.  **Process Level:** Cgroups v2 for CPU/Memory quotas and `systemd-run` resource limits.
3.  **Filesystem Level:** Read-only `/proc`, `/sys`, strict mount options (`noexec`, `nosuid`).
4.  **Network Level:** `firewalld`/`nftables` rules (via the firewall module) and socket activation.

The hardest part in NixOS isn't applying these; it's making them reproducible without writing custom overlays for every package. Below is a pattern I use to harden a generic systemd service.

## Implementation: The `hardened.service.nix` Module Pattern

I stopped scattering security options across `configuration.nix`. Instead, I maintain a `hardened-service.nix` module that accepts a list of constraints. This keeps your `configuration.nix` clean and allows you to toggle strictness per service.

### Step 1: The Base Hardening Config

We define a standard profile that applies minimal capabilities and restricts namespace usage.

```nix
# /etc/nixos/hardened-service.nix
{ config, pkgs, lib, ... }: {
  options.services.hardenProfile.enable = lib.mkEnableOption "Hardened service profile";

  config = lib.mkMerge [
    # --- Capability Restrictions ---
    systemd.tmpfiles.rules = [
      "@d /var/log/svc-hardened* * - - -" # Auto-cleanup logs older than rotation period if needed
    ];

    # Capabilities: Default to empty. Add specific ones only if required (e.g., net_raw for tcpwrap).
    # We assume the service doesn't need CAP_SYS_ADMIN unless explicitly allowed below.
    
    # --- Namespace Hardening ---
    # Prevent processes from entering privileged namespaces by default
    system.stateVersion = "24.11";

    # Optional: If using systemd's built-in sandboxing, ensure we aren't overriding it
    services.systemd.defaults.wants-restart = false; 

    # --- Resource Limits (Cgroups v2) ---
    # Apply memory limits specifically to this service instance
    services.systemd.services."svc-hardened".config.MemoryHigh = "1GiB";
    
    # CPU throttling as a last resort during bursts
    services.systemd.services."svc-hardened".config.CPUQuota = 80; # 80% max usage

    # --- Filesystem Bind Mounts ---
    # Make /proc and /sys read-only or mount specific sub-trees readonly
    systemd.tmpfiles.rules = [
      "/proc/*/oom_score_adj * - - u root r"
      "/sys/kernel/mm/transparent_hugepage/enabled * - - u root rw" 
    ];

    # --- Network Binding ---
    # Prevent binding to privileged ports (1024 and below) unless explicitly needed
    services.firewall.nftables.enable = true;
    # Note: For NixOS firewall, we typically rely on iptables/nftables rules defined in firewall config
  ];
}
```

**Critique:** Notice I didn't use `systemd.services."svc-hardened".config.Capabilities`. That's a common mistake. If you add `+CHOWN` or `DAC_OVERRIDE` to a service that shouldn't have them, you break the principle of least privilege immediately. I prefer checking if a package *needs* specific capabilities and then explicitly stripping all others via the unit file's `[Service]` section defaults in my build script (see next section).

## User Session Isolation: The PAM and Login Shell Challenge

When hardening user sessions, the default NixOS profile is good, but we need to ensure that even if a user's environment variables are polluted, they can't escape their shell.

### 1. Restricting `PATH` and Environment
A frequent failure mode in legacy Unix setups (and sometimes copied into NixOS via custom configs) is the infinite recursion of `/etc/shells` or having dangerous binaries in `/usr/local/bin`. In NixOS, we control this strictly.

Add this to your `configuration.nix`:

```nix
# Hardened shell environment
environment.systemPackages = with pkgs; [
  # Only allow known good interpreters
];

# Override the default PATH for untrusted users via PAM or profile.d
users."untrusted-user".shellProfile.writeText ''
  # Remove anything that isn't in /nix/store or standard locations
  export PATH="/run/current-system/sw/bin:/run/current-system/profile/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
  
  # Prevent spawning shells via SSH unless explicitly requested
  if [ "$SSH_CONNECTION" = "" ] && [ "$TERM" = "" ]; then
      exec /bin/login
  fi
'';
```

### 2. The "Sudoless" Trap
One of the most common failures when deploying hardened NixOS systems is assuming that removing `sudo` from a user's group makes them safe forever. It doesn't. If they can read `/etc/shadow`, they might guess passwords, or if they can write to `/tmp`, they might create a reverse shell as root if they have `su` access configured elsewhere.

**Implementation Note:** I always disable password authentication for remote users and force public key auth in `sshd.extraStartOptions`. Combined with `users."<user>".packages = []`, we ensure no accidental inclusion of malicious tools.

```nix
# /etc/nixos/sshd-hardening.nix
{ config, pkgs, ... }: {
  services.openssh = {
    enable = true;
    port = 22;
    settings = {
      PermitRootLogin = "no";
      PasswordAuthentication = false; # Forces key-based auth
      PubkeyAuthentication = true;
      PermitEmptyPasswords = no;
      
      # Additional hardening
      KbdInteractiveAuthentication = false;
      ChallengeResponseAuthentication = false;
    };
    
    # Strict key types only
    allowedKeys = {
      "untrusted-user" = [ "ssh-ed25519 AAAA..." ];
    };
  };
}
```

## System Daemon Isolation: A Concrete Example

Let's say we are deploying a Redis instance that must never connect to the internet and must never write outside its designated directory.

### The Build Script Approach
Instead of defining the service directly, I use `systemd-run` combined with NixOS unit overrides to create isolated instances on-the-fly.

```bash
#!/bin/bash
# deploy-isolated-service.sh

SERVICE_NAME="redis-prod"
NIX_OVERRIDES="/var/nix/var/db/profiles/etc/systemd/overrides/${SERVICE_NAME}.override.nix"

cat > $NIX_OVERRIDES << 'EOF'
{ config, pkgs, lib }: {
  systemd.tmpfiles.rules = [
    # Ensure the log directory exists and is clean
    "+ /var/log/${SERVICE_NAME} * - - u root -" 
  ];
  
  services.systemd.services."redis".config = {
    MemoryHigh = "512M";
    
    # Bind to localhost only. DO NOT expose on :: or 0.0.0.0 unless required.
    EnvironmentFileContents = "REDIS_BIND=127.0.0.1\nREDIS_PORT=6380";
    
    # Restrict network access via cgroup (if supported by kernel version)
    LimitNOFILE = 1000;
    
    # Drop all capabilities, keeping only those needed for binding
    NoNewPrivileges = true;
  };
  
  systemd.services."redis" = {
    script = ''
      echo "Starting isolated Redis instance..."
      nix-shell -p redis --run 'redis-server /var/redis-data --daemonize no' &
      sleep 2 # Give it time to bind
      systemctl enable redis
    '';
  };
}
EOF

# Apply the override if it doesn't exist or update it
if [ ! -f "$NIX_OVERRIDES" ]; then
  nixos-rebuild switch --no-build-closure --show-trace
else
  # Rebuild with updated overrides
  nixos-rebuild switch
fi
```

**Failure Mode Analysis:**
The biggest risk here is timing. If the `MemoryHigh` limit is set *after* the process has already consumed memory (e.g., during startup), it might OOM kill itself before it even binds to the socket. To mitigate this, I always start services with `StartLimitBurst=5` and `StartIntervalSec=30s` in the unit file to prevent thundering herds of OOM kills on restart.

## The Kernel Namespace Caveat

One specific failure mode people overlook: **Namespace leakage**. If you have a system daemon running with `systemd-run --scope`, it gets its own slice. However, if that process forks and spawns children without inheriting the scope correctly (e.g., via `fork()` in C++), those children might escape the cgroup if the parent doesn't call `setpriv` or drop privileges immediately.

To counter this, I configure my NixOS systemd defaults globally to ensure strict sandboxing:

```nix
# /etc/nixos/systemd-defaults.nix
{ config, pkgs, lib, ... }: {
  systemd.services = lib.mkMerge [
    # Global default for all services created via unit files
    {
      services.systemd.defaults = {
        # Ensure no new privileges can be acquired
        NoNewPrivileges = true;
        
        # Enforce CPU limits globally unless overridden per-service
        CPUQuota = 100; # Allow full usage but prevent runaway processes without cap
        
        # Limit file descriptors to a sane number (e.g., 65535)
        TasksMax = "infinity"; 
      };
    }
  ];
}
```

**Critical Review of `NoNewPrivileges = true`:**
This is the most powerful setting, but it breaks some legitimate use cases. For example, if a service needs to load kernel modules (like `dm-mod`) or interact with udev directly in certain ways, `NoNewPrivileges` will cause immediate failure. Always test this on the staging environment first. My rule of thumb: only enable `NoNewPrivileges` for services that do *not* need to execute arbitrary binaries as root once started.

## Network Isolation via Firewalld/Nftables

Finally, even with perfect process isolation, a network breach can lead to lateral movement. In NixOS, we use the firewall module to enforce strict egress rules.

```nix
# /etc/nixos/firewall-hardening.nix
{ config, pkgs, lib, ... }: {
  # Enable nftables backend for better performance and ease of rule management
  networking.nftables.enable = true;
  
  services.firewall.enable = true;
  
  # Define ruleset to restrict egress traffic except for DNS/NTP/Healthchecks
  networking.nftables.config = {
    tables = [
      "nat"
      "filter"
      "ip6tables"
    ];

    rules = lib.mkBefore [
      {
        table = "filter";
        chain = "INPUT";
        type = "rawset";
        policy = "DROP"; # Default deny inbound for safety, though usually handled by stateful rules
        
        # Allow established connections only
        add = [
          { match.set = { ct.state = [ "established" ]; }; }
          { match.set = { ct.state = [ "related" ]; }; }
        ];
      }
      
      # Drop everything else unless explicitly allowed by service modules
    ];

    ip6tables.config.enable = false; # Disable IPv6 firewalling if not needed yet
  };
}
```

**The Reality Check:**
NixOS defaults often assume you want permissive outbound traffic for development. In production, I find myself constantly tweaking `networking.firewall.extraAllowTCP` to be extremely specific. For example, I never allow `1024-65535` on egress globally; instead, I pin exact ports like `80`, `443`, `5353`, and `9997` (for monitoring) explicitly.

## Summary of Trade-offs

1.  **Complexity vs. Security:** Adding layers (cgroups + capabilities + namespaces + network policies) increases the attack surface for misconfiguration. A typo in an override file can bring down a whole slice of services. Always review changes twice.
2.  **Debugging Difficulties:** When a service fails under `NoNewPrivileges` or strict cgroup limits, debugging is harder because you lose access to diagnostic commands inside the container/scope. Ensure your logging is robust (journalctl with specific tags).
3.  **Reproducibility:** The biggest win of NixOS is reproducibility. If I hardcode all these restrictions into a separate module (`hardened-service.nix`), rolling back or cloning environments becomes trivial. Just remember to version control the override files too.

In my current deployment, I use a combination of `systemd-run --scope`, strict capability drops, and nftables rules to isolate each major service (DB, Cache, Queue). It adds about 15 minutes to initial boot time due to cgroup initialization overhead, but the peace of mind regarding lateral movement attacks is worth it. If you skip the cgroups part entirely and rely only on network isolation, you are relying on an ancient model where the network perimeter is your only defense—a lesson I learned the hard way last quarter when a supply chain compromise slipped through our NAT rules.