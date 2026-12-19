# WSL 2 Local Kubernetes, Docker & Git Setup Guide

Complete end-to-end setup guide for running **Docker Engine (with auto-start)**, **`kubectl`**, **Minikube**, **Helm**, **Bash shortcuts**, and **Git/GitHub SSH** on Ubuntu 22.04 inside Windows Subsystem for Linux (WSL 2).

---

## 1. Windows Host Setup (WSL 2 & Windows Terminal)

### Install WSL 2 & Ubuntu
Open **Windows PowerShell (Administrator)** and run:
```powershell
wsl --install
```
1. Reboot Windows when prompted.
2. When Ubuntu launches automatically after reboot, create your Linux username and password.

### Essential Windows Host Commands
- **Shut down WSL (reclaim RAM or apply `/etc/wsl.conf` changes):**
  ```powershell
  wsl --shutdown
  ```
- **List installed Linux distributions and WSL versions:**
  ```powershell
  wsl --list --verbose
  ```
- **Open current Linux folder in Windows File Explorer (run inside Ubuntu):**
  ```bash
  explorer.exe .
  ```
- **Access Windows `C:\` drive from Ubuntu:**
  ```bash
  cd /mnt/c/
  ```

### Custom Windows Terminal CMD Profile (`settings.json`)
Press `Ctrl + ,` in Windows Terminal, click **Open JSON file**, and add a profile inside `"profiles" -> "list"` (generate a unique GUID in PowerShell with `[guid]::NewGuid()`):
```json
{
    "guid": "{12345678-1234-1234-1234-123456789abc}",
    "name": "Custom CMD - Dev",
    "commandline": "cmd.exe /k \"echo Environment Ready && prompt PG\"",
    "startingDirectory": "C:\\Projects",
    "tabColor": "#0078D7",
    "colorScheme": "One Half Dark",
    "environment": {
        "APP_ENV": "development"
    },
    "hidden": false
}
```
*(Use `/k` so the window stays open after running startup commands; `/c` closes immediately.)*

---

## 2. Automated Environment Installation (`setup.sh`)

Run this script inside Ubuntu WSL to install **Git**, **Docker Engine** (configured to auto-start via `systemd`), **`kubectl`**, **Minikube**, **Helm**, and **Bash auto-completion/aliases**:

```bash
#!/usr/bin/env bash
set -euo pipefail

K8S_VER="v1.38"
DOCKER_HOST="download.""docker.com"
K8S_HOST="pkgs.""k8s.io"
GH_HOST="github.""com"
RAW_HOST="raw.""githubusercontent.com"

echo "=== 1/5: Installing Prerequisites, Git & Docker Engine ==="
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg bash-completion git

sudo install -m 0755 -d /etc/apt/keyrings
if [ ! -f /etc/apt/keyrings/docker.gpg ]; then
  curl -4 -fsSL "https://\${DOCKER_HOST}/linux/ubuntu/gpg" | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
fi

echo \
  "deb [arch=\((dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://\){DOCKER_HOST}/linux/ubuntu \
  \((. /etc/os-release && echo "\)VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "\$USER"

if ! grep -q "systemd=true" /etc/wsl.conf 2>/dev/null; then
  sudo tee /etc/wsl.conf > /dev/null <<WSLCONF
[boot]
systemd=true
WSLCONF
fi

sudo systemctl enable docker.service 2>/dev/null || true
sudo systemctl enable containerd.service 2>/dev/null || true

echo "=== 2/5: Installing kubectl (\${K8S_VER}) ==="
sudo rm -f /etc/apt/sources.list.d/kubernetes.list /etc/apt/keyrings/kubernetes-apt-keyring.gpg
curl -4 -fsSL "https://\({K8S_HOST}/core:/stable:/\){K8S_VER}/deb/Release.key" | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://\({K8S_HOST}/core:/stable:/\){K8S_VER}/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list > /dev/null
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubectl

echo "=== 3/5: Installing Minikube ==="
curl -4 -fL -o /tmp/minikube-linux-amd64 "https://\${GH_HOST}/kubernetes/minikube/releases/latest/download/minikube-linux-amd64"
sudo install /tmp/minikube-linux-amd64 /usr/local/bin/minikube
rm -f /tmp/minikube-linux-amd64

echo "=== 4/5: Installing Helm ==="
sudo rm -f /etc/apt/sources.list.d/helm-stable-debian.list /usr/share/keyrings/helm.gpg
curl -4 -fsSL "https://\${RAW_HOST}/helm/helm/main/scripts/get-helm-3" | bash

echo "=== 5/5: Configuring Bash Auto-Completion & Aliases ==="
if ! grep -q "# --- Kubernetes, Minikube & Helm Auto-Completion ---" ~/.bashrc; then
  cat << 'BASHRC' >> ~/.bashrc

# --- Kubernetes, Minikube & Helm Auto-Completion ---
source  Settings -> SSH and GPG keys
cat ~/.ssh/id_ed25519.pub

# 3. Auto-start ssh-agent in ~/.bashrc so passphrase is asked only once per WSL session
cat << 'EOF' >> ~/.bashrc

if [ -z "\$SSH_AUTH_SOCK" ]; then
   eval "\$(ssh-agent -s)" > /dev/null
   ssh-add ~/.ssh/id_ed25519
fi
