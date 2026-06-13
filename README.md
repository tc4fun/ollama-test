# Local LLM Stack on macOS — Setup Summary

## Overview

A fully local LLM stack running on macOS with Apple Silicon (Mac Studio, 64GB unified RAM):
- **Ollama** — serves LLM models locally, no cloud, no API costs
- **Colima + Docker** — lightweight Linux container runtime (no Docker Desktop needed)
- **Open WebUI** — browser-based ChatGPT-style frontend, accessible from any machine on the LAN

```
Browser (any machine on LAN)
        │  http://<mac-ip>:3000
        ▼
Open WebUI (Docker container, port 3000→8080)
        │  http://host.docker.internal:11434
        ▼
Ollama service (native on macOS, port 11434)
        │
        ▼
LLM models (pulled via ollama pull)
```

---

## Step 1 — Install and Start Ollama

```bash
brew install ollama
brew services start ollama
```

Verify it's running:

```bash
curl http://localhost:11434
# Expected: Ollama is running
```

---

## Step 2 — Pull and Test a Model

```bash
ollama run qwen2.5:3b
# /bye to exit
```

List installed models:

```bash
ollama list
```

---

## Step 3 — Expose Ollama on LAN (for Docker and other machines)

By default Ollama binds to `127.0.0.1` only. To allow Docker containers and LAN machines to reach it:

```bash
launchctl setenv OLLAMA_HOST "0.0.0.0:11434"
brew services restart ollama
```

Verify it's binding on all interfaces:

```bash
lsof -i :11434
# Look for *:11434 not localhost:11434
```

---

## Step 4 — Install Colima + Docker CLI

```bash
brew install colima docker docker-compose
```

Start Colima now, and register it to auto-start on every login:

```bash
colima start                   # start immediately
brew services start colima     # auto-start on login (run both)
```

Verify Docker works:

```bash
docker run hello-world
```

Link the compose plugin so `docker compose` (with space) works:

```bash
mkdir -p ~/.docker/cli-plugins
ln -sfn $(brew --prefix)/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose
docker compose version   # should print version
```

> **Why Colima instead of Docker Desktop?** Colima is a lightweight open-source Linux VM — CLI only, no GUI, no licensing restrictions. Behaves identically to Docker on Linux.

---

## Step 5 — Run Open WebUI via Docker Compose

Create a directory and compose file:

```bash
mkdir -p ~/docker/open-webui
cat > ~/docker/open-webui/docker-compose.yml << 'EOF'
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
    volumes:
      - open-webui:/app/backend/data
    restart: unless-stopped

volumes:
  open-webui:
EOF
```

Start it:

```bash
cd ~/docker/open-webui
docker-compose up -d
```

Useful commands:

```bash
docker-compose up -d      # start in background
docker-compose down       # stop
docker-compose pull       # update to latest image
docker-compose logs -f    # follow logs
```

- `-p 3000:8080` — maps Mac port 3000 to container's internal port 8080
- `host.docker.internal` — Docker's built-in hostname that resolves to the Mac host
- `restart: unless-stopped` — container auto-restarts after reboot (once Colima is up)
- Volume `open-webui` persists chat history and settings — safe to remove/recreate the container

First-time setup: browse to `http://localhost:3000`, click **Sign up**, create an admin account (local only, no external service).

---

## Step 6 — Pull Production Models

With 64GB unified RAM you can run large models comfortably:

```bash
# Best all-rounder — MoE, fast, 128K context
ollama pull qwen3:30b-a3b

# Best for coding / Claude Code integration
ollama pull qwen2.5-coder:32b

# Strongest general reasoning (fits in 64GB at Q4)
ollama pull llama3.3:70b
```

Models appear in Open WebUI's dropdown immediately after pulling — no restart needed.

---

## Using Open WebUI

- Access from Mac: `http://localhost:3000`
- Access from LAN: `http://<mac-ip>:3000`
- Switch models: click the model name dropdown at the top of the chat window
- Compare models: use Arena/multi-model mode to send the same prompt to two models side by side

---

## Qwen3 Thinking Mode

Qwen3 models have a built-in reasoning mode (like DeepSeek R1), on by default:

```bash
ollama run qwen3:30b-a3b --no-think   # fast, direct responses
ollama run qwen3:30b-a3b --think      # slow, deep reasoning
```

In chat, append `/think` or `/no_think` to any message to toggle mid-conversation.

> For Claude Code agentic tasks, `--no-think` is recommended — thinking mode burns tokens unnecessarily on file edits and bash commands.

---

## Connect Claude Code to Ollama

```bash
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
export ANTHROPIC_BASE_URL=http://localhost:11434

claude --model qwen3:30b-a3b
```

> **Context window:** Ollama defaults to 2K–4K tokens. Claude Code needs at least 64K. Create a Modelfile to override:
> ```
> FROM qwen3:30b-a3b
> PARAMETER num_ctx 65536
> ```
> Then `ollama create qwen3-cc -f Modelfile` and use `qwen3-cc` as your model name.

---

## Security Note

Ollama has **no authentication**. Binding to `0.0.0.0` exposes the API to your entire network — anyone can pull, run, or delete models via the API. Fine for a trusted home LAN. For anything else, put a reverse proxy with auth (nginx/Caddy) in front of port 11434, or only expose Open WebUI (port 3000) which has its own user accounts.

---

## Key Concepts

| Term | What it is |
|------|-----------|
| `ollama serve` | Starts the Ollama background service |
| `ollama pull` | Downloads a model (appears in WebUI immediately) |
| `ollama run` | CLI chat client — for quick terminal tests only |
| `ollama list` | Lists all downloaded models |
| Colima | Lightweight Linux VM that runs Docker containers on macOS |
| `host.docker.internal` | Docker's hostname that resolves to the Mac host from inside a container |
| `ANTHROPIC_BASE_URL` | Env var that redirects Claude Code from Anthropic's cloud to a local endpoint |