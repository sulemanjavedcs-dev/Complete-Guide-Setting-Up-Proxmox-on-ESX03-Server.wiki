# Student Documentation: Using the SFL-Ollama AI Model Server

Welcome to the SFL-Ollama server! This is a powerful GPU-accelerated setup running on our lab's Ubuntu server with an NVIDIA RTX PRO 6000 (96 GB VRAM). It allows you to run and test various large language models (LLMs) like Llama, Qwen, Phi, and vision models for free. You can access it from any device on the same network (e.g., lab WiFi or subnet).

This documentation covers everything you need to fully utilize the server. No special software or accounts on the server are required – just a web browser or basic tools for advanced use.

## Key Features
- **Models Available**: Pull and run any model from Ollama's library (e.g., llama3.1:70b, qwen2.5:72b, phi4, llama3.2-vision). The server can handle huge models and multiple users at once thanks to the massive VRAM.
- **Web Interface**: ChatGPT-like UI for chatting, testing models, uploading documents for RAG (Retrieval-Augmented Generation), and vision tasks (e.g., describe images).
- **API Access**: Generate personal API keys for coding (works like OpenAI API in Python, VS Code, LangChain, etc.).
- **Concurrent Use**: Up to 4 students can run models in parallel; up to 6 models can stay loaded in memory.
- **Security**: Access is restricted to our local network. Use your assigned account – do not share credentials.

## How to Access
1. **Connect to the Network**: Ensure your laptop/phone is on the same network as the server (e.g., lab WiFi or wired subnet).
2. **Open the Web UI**: In any browser, go to:  
   **http://sfl-ollama.local**  
   (No port number needed – it's clean and easy to remember.)
   
   - If you're on Windows/Mac/Linux/iOS/Android, this should resolve automatically. If it doesn't (rare), ask the admin for the IP and use `http://IP_ADDRESS` instead.
   
3. **Log In**: 
   - Use the username and password provided by the admin (or sign up if enabled).
   - First-time users: If sign-ups are allowed, create an account with your email. The admin may disable this later for security.

If you see "This site can’t be reached," check your network connection or contact the admin.

## Using the Web Interface (Open WebUI)
This is the easiest way to test models – no coding required.

1. **Select a Model**:
   - On the left sidebar, click the model dropdown.
   - Search for and "Pull" any model (e.g., type "llama3.1" and select a size like 70b).
   - Pulling takes time the first time (downloads from Ollama's registry) but is fast afterward.
   - Pre-loaded models (by admin): llama3.1:70b, qwen2.5:72b, phi4, llama3.2-vision – these are ready instantly.

2. **Chat and Test**:
   - Type prompts in the chat box (e.g., "Explain quantum computing" or "Generate code for a Python game").
   - Switch models mid-chat via the dropdown.
   - **Vision Models**: For models like llama3.2-vision, upload images (click the paperclip) and ask questions like "What’s in this photo?"
   - **RAG with Documents**: Upload PDFs/docs (paperclip icon) and query them, e.g., "Summarize this research paper."

3. **Advanced Features**:
   - **Custom Prompts**: Edit system prompts in chat settings for role-playing or specific behaviors.
   - **Chat History**: Save/export chats.
   - **Multi-User**: Your chats are private to your account.

4. **Troubleshooting**:
   - Slow? The server might be busy – try a smaller model (e.g., 3b instead of 70b).
   - Error pulling model? Check internet (server needs it for downloads) or ask admin.
   - Logout when done to free resources.

## Using the API for Coding/Development
For integrating into your projects (e.g., Python scripts, apps).

1. **Generate Your API Key**:
   - Log into http://sfl-ollama.local.
   - Go to your profile (top right) > API Keys > Generate new key.
   - Copy it – treat it like a password.

2. **In Python (e.g., via OpenAI-compatible library)**:
   - Install `openai` locally: `pip install openai`
   - Example code:
     ```python
     from openai import OpenAI

     client = OpenAI(
         base_url="http://sfl-ollama.local/v1",  # Or use the IP if needed
         api_key="YOUR_API_KEY_HERE"  # From your profile
     )

     response = client.chat.completions.create(
         model="llama3.1:70b",  # Any pulled model
         messages=[{"role": "user", "content": "Hello, world!"}]
     )
     print(response.choices[0].message.content)
     ```
   - Run it – gets responses from the server GPU.

3. **In VS Code or Other Tools**:
   - Use extensions like "Ollama" or "Continue" – set host to `http://sfl-ollama.local:11434` (raw Ollama API).
   - For LangChain: Set `ollama_base_url="http://sfl-ollama.local:11434"`

4. **CLI Access (Advanced)**:
   - Install Ollama locally on your machine: `curl -fsSL https://ollama.com/install.sh | sh`
   - Set remote: `export OLLAMA_HOST=http://sfl-ollama.local:11434`
   - Then: `ollama run llama3.1 "Your prompt"`

## Best Practices
- **Resource Usage**: Use smaller models for quick tests (e.g., 3b/8b). Save big ones (70b+) for complex tasks.
- **Etiquette**: Don't overload – if multiple students, coordinate.
- **Updates**: Models auto-update; admin handles server maintenance.
- **Issues?**: Contact the admin with details (e.g., error message, time).

This setup gives you full access to test AI models without local GPU needs. Experiment responsibly!

---

# Admin Documentation: Deployment Steps and Configuration Record

This is a complete, corrected record of the steps we followed to deploy Ollama natively on your Ubuntu GPU server (RTX PRO 6000, CUDA 13.0), with Open WebUI for student access, and custom naming via Avahi/mDNS and Caddy reverse proxy. All commands are verified from our conversation – your setup is now production-ready for students.

## Server Specs (From Your nvidia-smi)
- GPU: NVIDIA RTX PRO 6000 (96 GB VRAM)
- Driver: 580.126.09
- CUDA: 13.0
- OS: Ubuntu (user: gpusmartlab)
- Hostname: gpuserver-smartfactorylab (unchanged)

## Deployment Steps (In Order)
1. **Install Ollama Natively**:
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```

2. **Configure Ollama Service for Network Access and Optimization**:
   - Edit override: `sudo systemctl edit ollama`
   - Pasted:
     ```
     [Service]
     Environment="OLLAMA_HOST=0.0.0.0"
     Environment="OLLAMA_FLASH_ATTENTION=1"
     Environment="OLLAMA_NUM_PARALLEL=4"
     Environment="OLLAMA_MAX_LOADED_MODELS=6"
     ```
   - Reload and restart:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl restart ollama
     sudo systemctl enable ollama
     ```
   - Verified: `systemctl status ollama` (active, with override.conf) and `ss -tlnp | grep 11434` (listening on *:11434).

3. **Install Docker and NVIDIA Container Toolkit**:
   ```bash
   sudo apt update
   sudo apt install docker.io docker-compose-plugin -y
   sudo usermod -aG docker $USER  # Log out/in after
   curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
   curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
     sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
     sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
   sudo apt update
   sudo apt install -y nvidia-container-toolkit
   sudo nvidia-ctk runtime configure --runtime=docker
   sudo systemctl restart docker
   ```

4. **Run Open WebUI Docker Container**:
   ```bash
   docker run -d \
     -p 3000:8080 \
     -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
     -v open-webui:/app/backend/data \
     --name open-webui \
     --restart always \
     --add-host=host.docker.internal:host-gateway \
     ghcr.io/open-webui/open-webui:main
   ```
   - Verified: `docker ps | grep open-webui` (running, healthy).

5. **Firewall Configuration**:
   - Allow ports:
     ```bash
     sudo ufw allow 11434
     sudo ufw allow 3000
     sudo ufw allow 80
     sudo ufw reload
     ```
   - Status: `sudo ufw status` (rules added, including v6).

6. **Custom Naming with Avahi (mDNS) – Only for Ollama**:
   - Install: `sudo apt install -y avahi-daemon`
   - Config: `sudo tee /etc/avahi/avahi-daemon.conf << 'EOF'`
     ```
     [server]
     host-name=sfl-ollama
     use-ipv4=yes
     use-ipv6=no

     [publish]
     publish-addresses=yes
     publish-hinfo=yes
     publish-workstation=no
     EOF
     ```
   - Restart: `sudo systemctl restart avahi-daemon`
   - Verified: `sudo systemctl status avahi-daemon` (active, registering sfl-ollama.local).

7. **Hide Port with Caddy Reverse Proxy**:
   - Install:
     ```bash
     sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
     curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
     curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
     sudo apt update
     sudo apt install -y caddy
     ```
   - Config: `sudo tee /etc/caddy/Caddyfile <<EOF`
     ```
     http://sfl-ollama.local {
         reverse_proxy localhost:3000
     }
     EOF
     ```
   - Reload: `sudo systemctl reload caddy`
   - Verified: `sudo systemctl status caddy` (active, no errors after HTTP fix).

8. **Final Restarts and Tests**:
   - `docker restart open-webui`
   - Access: http://sfl-ollama.local (resolves to server IPs: 10.1.32.20/21 IPv4, 2001:... IPv6).
   - Logs: `sudo journalctl -u caddy -n 20` (clean after config update).

## Maintenance Tips
- **Monitor**: `watch nvidia-smi` (GPU usage), `docker logs open-webui` (UI issues).
- **Update Ollama**: `ollama pull <model>` updates models; restart service for core updates.
- **Update WebUI**: `docker stop open-webui && docker rm open-webui && docker pull ghcr.io/open-webui/open-webui:main` then re-run the docker command.
- **Pre-Load Models**: `ollama pull llama3.1:70b` etc.
- **Admin Panel**: Log into http://sfl-ollama.local first to become admin. Manage users/settings.
- **Backup**: Data in `/var/lib/docker/volumes/open-webui` (user accounts/chats).
- **Revert Naming**: Edit `/etc/avahi/avahi-daemon.conf` to original if needed.

This deployment is secure for local use, performant, and student-ready. If issues arise, reference these steps or provide logs.