# Kubernetes Practice Project: Multi-Service Web App

## Project Overview

This is a **Kubernetes practice project** to learn standard Kubernetes concepts using **k3s** and Docker on a local Ubuntu VM.  
The project includes:

- **Two Deployments** (`webapp1`, `webapp2`)  
- **ConfigMaps** to provide HTML content  
- **Services** (NodePort) to expose pods  
- **Ingress** to route HTTP traffic based on paths (`/app1`, `/app2`)  
- **Labels & Selectors** to link services to pods  
- **Host-Only VM access** from host machine

---

## Prerequisites

- Ubuntu Server VM (Oracle VirtualBox)  
- Two network adapters: NAT (internet) + Host-Only (host access)  
- **Docker** installed and running  
- **k3s** installed and running (`sudo systemctl status k3s`)  
- `kubectl` alias setup:

```bash
alias kubectl='sudo k3s kubectl'
