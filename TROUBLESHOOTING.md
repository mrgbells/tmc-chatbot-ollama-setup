### TROUBLESHOOTING & INSTALL GUIDE — Too Many Cables Chatbot (Ollama + Docker)

#### Overview
This document walks a beginner through troubleshooting and fixing common connectivity issues when running the TMC Chatbot that depends on a local Ollama model server and a Dockerized Flask frontend.

#### Root Causes
- IP mismatch between the address provided and the actual VM IP.
- Ollama binding to 127.0.0.1 only (not reachable from Docker containers).
- Docker compose using `network_mode: host` (complicates port mapping).
- Model not pulled on the Ollama host.

#### Step-by-Step Fix

1. **Confirm VM IP:** Run `ip addr | grep inet` to find your IP (e.g., 10.0.0.231).
2. **Configure Ollama:** Run `sudo systemctl edit ollama.service` and add `Environment="OLLAMA_HOST=0.0.0.0"`. Restart with `sudo systemctl daemon-reload && sudo systemctl restart ollama`.
3. **Pull Model:** Run `ollama pull granite3.1-moe:3b`.
4. **Fix Docker Compose:** Remove `network_mode: host`, add `ports: - "5000:5000"`, and update `OLLAMA_BASE_URL`.
5. **Restart:** Run `sudo docker compose down && sudo docker compose up -d --build`.

---

Author: Abel Chigombe
