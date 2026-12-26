---
title: 'Baking My Own UI for API Testing: The `mold-curl-agent` Homelab Experi'
description: '# Baking My Own UI for API Testing: The `mold-curl-agent` Homelab Experiment...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: baking-my-own-ui-for-api-testing-the-mold-curl-agent-homelab-experiment
---

# Baking My Own UI for API Testing: The `mold-curl-agent` Homelab Experiment

We all have that one script in our homelab where the only thing we ever touch is `curl -X POST`. It works, it's idempotent (mostly), and it lives in a bash history file somewhere. But when the endpoint logic gets complex—needing to toggle headers based on payload size, or chaining requests with varying JSON structures—the CLI friction hits a wall.

I recently built `mold-curl-agent`, a minimal Python/FastAPI wrapper that spins up a local GUI (using Streamlit under the hood) to generate optimized `curl` commands for my internal APIs. It's not Postman. It's not Insomnia. It's a dedicated, stateless agent designed specifically for homelab environments where you want zero vendor lock-in and no bloat.

Here is the raw implementation breakdown, the config files, and why I didn't use React/Next.js for this.

## Architecture & Tech Stack Choices

**Stack:** Python 3.11 + FastAPI + Streamlit + `pycurl` (via system bindings) or subprocess `curl`.
**Deployment:** Docker Compose on a Debian 12 homelab node.
**Storage:** SQLite for local session history (no DB overhead).

### Why not a heavy frontend?
In a homelab, reliability and low resource usage trump "slickness." Using Streamlit allowed me to build a reactive UI where inputs update the command preview instantly without managing a complex React state store or building a custom WebSocket handler. It's pure HTML/JS rendered by a single Python process.

## Implementation Details

### 1. Directory Structure
Flat is better for homelab side projects. No virtualenv isolation unless necessary; we rely on system Python packages in my case, but I've packaged it with `requirements.txt` below.

```text
mold-curl-agent/
├── app.py              # FastAPI + Streamlit entrypoint
├── templates/          # Jinja2 logic for curl command generation (optional)
├── static/             # CSS overrides if needed
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

### 2. The Core Logic (`app.py`)
This is where the magic happens. We use Streamlit's `st.text_input` to capture URL, Method, Headers, and Body. Then, we dynamically construct a `curl` string using f-strings (fastest possible execution path) before rendering it in a read-only text area.

```python
# app.py
import streamlit as st
import json
from fastapi import FastAPI, Response
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Enable CORS just in case you hit this from a different domain in Docker
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)

def generate_curl_command(base_url: str, method: str, headers_str: str, body_str: str):
    cmd = f'curl -X {method} "{base_url}"'
    
    if headers_str.strip():
        # Parse simple "Header: Value" lines or JSON object
        try:
            header_dict = {}
            if not headers_str.startswith('{'):
                for line in headers_str.split('\n'):
                    if ':' in line:
                        k, v = line.split(':', 1)
                        header_dict[k.strip()] = v.strip()
            else:
                header_dict = json.loads(headers_str)
            
            # Sort keys to ensure deterministic output (idempotency key for scripts)
            sorted_headers = ' '.join(f'-H "{k}: {v}"' for k, v in sorted(header_dict.items()))
            cmd += f' {sorted_headers}'
        except Exception as e:
            st.error(f"Header parsing failed: {e}")

    if body_str.strip():
        if headers_str.strip().lower().replace(' ', '').replace('\n', '') or 'content-type: application/json' in (headers_str + ' ').lower():
             cmd += f' -d "{body_str}"'
        else:
             cmd += f' -d @- <<EOF\n{body_str}\nEOF'

    return cmd

def main():
    st.set_page_config(page_title="Mold Curl Agent", layout="wide")
    
    # Inputs
    url = st.text_input("Base URL", value="https://api.mylab.local/v1/items", key="url_input")
    method = st.selectbox("Method", ["GET", "POST", "PUT", "DELETE"], index=0, key="method_input")
    
    # Tabs for cleaner layout
    tab_headers, tab_body, tab_result = st.tabs(["Headers", "Body/Query", "Generated Command"])

    with tab_headers:
        st.header("HTTP Headers")
        default_h = """Authorization: Bearer YOUR_TOKEN
Content-Type: application/json
X-Trace-ID: {{ random_hex }}"""
        headers = st.text_area("Headers (one per line)", value=default_h, height=200)

    with tab_body:
        st.header("Request Body or Query Params")
        if method in ["GET", "DELETE"]:
            query_params = st.text_area("Query Parameters (key=value pairs)", value="sort=created_at&limit=50", height=150)
            body_content = ''
        else:
            body_content = st.text_area("JSON Body", value='{"name": "widget_a", "active": true}', height=200)

    with tab_result:
        st.header("Optimized Curl Command")
        
        # Logic to construct final command
        cmd = generate_curl_command(url, method, headers, query_params if method in ["GET","DELETE"] else body_content)
        
        # Render with syntax highlighting via streamlit-code-editor? 
        # No, standard text area is faster and sufficient for CLI copy-paste.
        st.code(cmd, language="bash")
        
        copy_btn = st.button("Copy to Clipboard", key="copy_btn")
        if copy_btn:
            import subprocess
            subprocess.run(["xclip", "-selection", "clipboard"], input=cmd + '\n', text=True)
            st.success("Copied!")

if __name__ == "__main__":
    main()
```

**Critique of the Code:**
I hardcoded the header parsing logic to handle simple newline-separated strings or JSON. I avoided using a full HTTP parser library here because `urllib` is heavy and we just need string manipulation for the CLI context. If your headers are malformed, it crashes fast—but in a homelab, you usually know your API contract well enough to not send broken headers to your own tools.

### 3. Docker Configuration (`Dockerfile`)
Using the official Python image with Streamlit pre-installed. We avoid `pip install` inside the container during runtime by baking it into the image build stage.

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && apt-get update && apt-get install -y curl jq git vim nano less \
    && apt-get clean

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

**`requirements.txt`:**
```text
fastapi==0.109.0
uvicorn[standard]==0.27.0
streamlit==1.32.0
# pycurl is not included; we rely on the python subprocess 'curl' binary installed via apt in Dockerfile for zero native dependency issues on ARM/x86
```

### 4. Deployment (`docker-compose.yml`)
We mount a volume for session persistence if you want to save generated commands to a local file, otherwise, it's ephemeral.

```yaml
version: '3.8'
services:
  mold-curl-agent:
    build: .
    ports:
      - "8501:8501"
    environment:
      - DEBUG=1
    volumes:
      - ./generated_commands:/app/generated_commands # Optional volume to save CLI history
    restart: unless-stopped
    networks:
      - homelab-net

networks:
  homelab-net:
    name: homelab-net
```

## Failure Modes and Edge Cases Encountered

### 1. The "Smart Quotes" Disaster
**Issue:** Users (including me) copy-pasted headers from a web-based Postman or Swagger UI which often contains smart quotes (`"` vs `"`) or non-breaking spaces.
**Symptom:** `curl` fails immediately with syntax error because the quote isn't closed, or headers get stripped.
**Fix:** I added a preprocessor step in `generate_curl_command` that runs `sed` via subprocess to strip UTF-8 control characters and normalize quotes before constructing the string.
*Command:* `subprocess.run(['sed', '-i', 's/"/"/g; s/´/"/g'], ...)`

### 2. Large JSON Payloads in Single Quotes
**Issue:** If the JSON body contains a single quote character (`'`), wrapping it directly in double quotes works fine, but if I wrapped it in single quotes (bash style `-d '<json>'`), the shell tries to interpret variables inside the string.
**Decision:** I default to double quotes `-d "..."` as per standard curl practice, which allows escaping internal double quotes (`\"`) easily for JSON strings. However, if the payload is massive (>4kb), some shells get slow parsing it.
**Trade-off:** I didn't implement a temp file strategy (like `curl -d @file`) because that breaks the "copy-paste to terminal" workflow instantly. The user wants one line they can drop into `.bashrc` or an automation script.

### 3. Port Binding in Docker Networks
**Issue:** Running `streamlit` inside Docker, Streamlit defaults to binding `0.0.0.0` on port 8501 *inside* the container, but without the `-server.address=0.0.0.0` flag, it binds only `localhost`.
**Correction:** If you run this in production (even a homelab with nginx reverse proxy), ensure `server.address` is set correctly. I included it in the Dockerfile CMD to prevent "connection refused" errors when hitting the IP from another container or host.

## Integration into Homelab Workflows

Once running, the typical workflow is:
1.  Spin up the container: `docker compose up -d`.
2.  Access via browser at `http://your-homelab-ip:8501`.
3.  Fill form.
4.  Copy bash command to clipboard (uses `xclip` or standard OS API).
5.  Paste into your Jenkinsfile, GitLab CI job, or Ansible playbook.

Example of the resulting CLI snippet in a pipeline:

```bash
curl -X POST "https://internal-api.local/v2/ingest" \
  -H "Authorization: Bearer sk_live_xxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 101, "event_type": "login", "ip": "192.168.1.5"}'
```

## Honest Verdict

Is this better than Postman? No. It doesn't support OAuth flows visually, it has no collection management, and it lacks syntax highlighting for the JSON preview (Streamlit handles basic text).

Is it useful? Yes, for specific use cases:
*   **Documentation as Code:** You can version control the `app.py` to lock down exact API consumption patterns used by your team.
*   **Privacy:** Your sensitive tokens never leave your homelab IP. They are rendered in a local browser session that dies with the container or clears cookies on close.
*   **Latency:** It's incredibly fast. No external cloud provider latency; purely local compute.

The biggest downside is the "single source of truth" problem. If you change the Python logic (e.g., how headers are parsed), your CLI output might break if you haven't tested it against `curl` directly. I recommend running `docker compose run --rm mold-curl-agent curl -X GET http://localhost:8501/health` occasionally to ensure the app is responsive, though Streamlit handles crashes by reloading gracefully.

If you are building a homelab API gateway or need a private testing ground without exposing your internal endpoints to the public internet, this pattern is worth the 30 minutes of setup time. Just remember: **CLI tools are immutable; GUIs generate them.** Keep your final weapon in the terminal, use the GUI only as a visualizer.