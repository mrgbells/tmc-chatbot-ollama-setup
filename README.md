# Too Many Cables Chatbot — Quick Start & Troubleshooting

This repository contains the setup and troubleshooting guide for running the Too Many Cables (TMC) Chatbot frontend with a local Ollama server on Ubuntu (VMware or bare-metal).

## Quick Start

1. **Find your VM IP:**
   ```bash
   ip addr | grep inet
   ```
2. **Make Ollama listen on all interfaces:**
   ```bash
   sudo systemctl edit ollama.service
   ```
   Add:
   ```ini
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0"
   ```
   Then:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```
3. **Pull required model:**
   ```bash
   ollama pull granite3.1-moe:3b
   ```
4. **Update `docker-compose.yml`:**
   - Remove `network_mode: host`
   - Add port mapping: `ports: - "5000:5000"`
   - Set `OLLAMA_BASE_URL` to `http://<YOUR_VM_IP>:11434`
5. **Start chatbot:**
   ```bash
   sudo docker compose up -d --build
   ```
6. **Open browser:**
   - http://localhost:5000 or http://<YOUR_VM_IP>:5000

## Troubleshooting

- Use `sudo docker logs -f tmc_chatbot_custom` to view logs.
- See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) for detailed steps.

---

Author: Abel Chigombe  
License: MIT
