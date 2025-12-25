# Cloudflare-Temporary-Tunnel-Setup-Guide

Quick guide to expose a local service to the internet using Cloudflare Tunnel.

---

# Install Cloudflare Tunnel In Linux (For Ubuntu):

```bash
sudo apt update
sudo apt install cloudflared
```
# Verify the Installation of Cloudflare:

```bash
cloudflared --version
```

# Initiallation of Temporary Tunnel :

```bash
cloudflared tunnel --url </Your URL with Port/>
```
Copy & Paste the generated temporary url in the result of the command

# Keep it running in the background (Even Terminal Closed) :

```bash
nohup cloudflared tunnel --url </Your URL with Port/> &
```
Copy & Paste the generated temporary url in the result of the command inside the nohup.out file:

# To Check logs in nohup.out:
```bash
tail -f nohup.out
```





