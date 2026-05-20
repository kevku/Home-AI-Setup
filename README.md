# Home-AI-Setup

## Journey through setting AI automations
I wanted to see what the hype was about with Openclaw and n8n automations. Additionally, I wanted to see what's the extent and power I can extract from local LLMs with the current resources I had. I wanted this assistant to help with research, analytics, and coding.
### Tech:
- Main PC with an Nvidia 4070 Super with an I7-9700K and 32GB of DDR4 Ram 
- Raspberry Pi 5 8GB, 
- Asus G14 (2021) Laptop with Nvidia 3060
- Old PC (Homelab) with Nvidia Nvidia 1070, AMD FX-8320, 16GB of DDR3 Ram
### Why so many parts?
My original thought was I would use my G14 laptop as an isolated environment for Openclaw to live utilizing "smaller" models like `qwen3.5:8b` as the main model to interact with. Then when my main PC would be up, I can run "larger" models like `qwen3:14b` or `deepseek-r1:14b` for better reasoning that Openclaw can reach out to. Additionally, I have zero-trust with LLM models for full complete access, so I dockerized each of the services and wanted Openclaw to interact n8n for controlled workflows. n8n would run 24/7 with the homelab and RPI was already running Traeffik as a reverse proxy. 
### Ollama 
Setup for Ollama on the main pc and G14, was relatively easy.
- Main PC (Windows): Download Ollama then from the terminal I pulled the models I wanted
- G14 Laptop (Linux/Ubuntu): Followed the [Guide](https://docs.ollama.com/docker) from Ollama to install the correct docker version for my laptop
  - In the Yaml compose file I did have to modify by adding: This is so that Openclaw's container can interact witht the Ollama container.
    ``` 
    networks:
      - default
      - ai-network 
    ```
    and at the bottom of the file:
    ```
    networks:
      default:
      ai-network:
        external: true
    ```
  - Then I created the network with `docker network create ai-network`
### Openclaw (Use Claude/GPT/Youtube to help with setup/issues)
1. Installing Openclaw was running `git pull https://github.com/openclaw/openclaw.git`.
2. Then copy `.env.example` into `.env` and running `openssl rand -hex 32` to generate an Openclaw gateway token to place in `.env`. This is also used to enter the Openclaw UI.
3. In the YAML of the Docker Compose, add the 2 network blocks from Ollama so Openclaw can interact with Ollama
    - Additionally add `user: "1000:1000"` to both `openclaw-gateway` and `openclaw-cli`. This assigns the services UID 1000 to have the right permissions to read and write and modify files.
4. Docker compose build, and run the container
    - When Reading the logs, it will have issues of accessing certain files or having permission to write files like `EACCES: permission denied, open '/home/node/.openclaw/openclaw.json'`, so I ran `sudo chown -R 1000:1000 ~/.openclaw`. 
    - This gave ownership of the directory to the node. (`.openclaw` directory was owned by root instead of the node user (UID 1000) inside the container)
5. Run `docker exec -it openclaw-openclaw-cli-1 bash` or your CLI container name to enter bash
    - Run `openclaw setup` and `openclaw onboard` and follow instructions to set up for your setup
    - When choosing the model, choose Ollama and local only for the setup. As for the base URL you can place it as `http://ollama:11434` as the source. (If ollama doesn't work, it's the container name of where your Ollama is in)
    - When hatching, keep things simple of what you want it to do and what it can't do so it does not take up too much of the context for these small models. This lives in `SOUL.md`.
      - Make the `SOUL.md` more detailed when using cloud models.
6. Set-up Telegram as the interface, I followed this Guide for the [Telegram Setup](https://www.youtube.com/watch?v=T-HZHO_PQPY&pp=ygUXb3BlbmNsYXcgbmV0d29yayBjaHVja3M%3D)
7. This completes the Openclaw setup and you can interact Openclaw through Telegram
### N8N
1. I installed n8n on to my homelab running CasaOS, which only required me to download from the App Store
2. Create a simple test workflow in n8n.
    - Webhook node — trigger with path `openclaw-test`, method POST
    - Respond to Webhook node — returns `{"status": "ok"}`
    - The production URL was `http://n8n.local/webhook/openclaw-test` (`n8n.local` was a local DNS resolution with Traeffik and updating G14 `vi /etc/hosts`).
      - You will run into issues of making webcall to local ip addresses, so the work around was using the `exec` call.
      - Openclaw is hardcoded such that it cannot make webcalls to local ip addresses which is why we needed `exec`.
    - In Telegram test it by telling Openclaw "Use the exec tool to run: curl -s -X POST http://n8n.local/webhook/openclaw-test -H “Content-Type: application/json” -d ‘{“message”:”hello from Openclaw”}’, then send me what you have recieved"
### Result & Experience
After running all of this, and experimenting the model sizes, `qwen3:8b` was able to execute the curl command but then gets confused with what to do with the response and spits out garbage. Additionally it tends to use the wrong tools and most of the time tries to use `message`. When switching to `qwen3:14b` it did better, but the main issue is that my main PC won't be on 24/7. I learned that these models especially `8b` models can't utilize tools that well, small context window, and is mainly good for summarizing texts. If you want a chatbot or have some quick online searches, this option is nice to play around.
### Pivot 
Working on only n8n as the main brain and keep the Openclaw an open option in the future for automation. Testing if `8b` will be smart enough with direct tool integration.