# Docker Engine in WSL2 (no Docker Desktop)

Docker Desktop needs a paid license for large companies. Docker Engine
(Apache 2.0) is free. Run it inside the WSL2 distro `Ubuntu-24.04`.

## One-time setup

### 1. Turn on systemd (inside Ubuntu: `wsl -d Ubuntu-24.04`)

```bash
sudo tee /etc/wsl.conf <<'EOF'
[boot]
systemd=true
EOF
```

Then in PowerShell: `wsl --shutdown`, and open Ubuntu again.

### 2. Install Docker Engine

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 3. Run docker without sudo

```bash
sudo usermod -aG docker $USER
sudo systemctl enable --now docker
```

Close and reopen Ubuntu, then: `docker run hello-world`.

### 4. Use `docker` from Windows PowerShell (optional)

Make the daemon also listen on localhost only:

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/override.conf <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://127.0.0.1:2375
EOF
sudo systemctl daemon-reload && sudo systemctl restart docker
```

In PowerShell:

```powershell
docker context create wsl --docker "host=tcp://127.0.0.1:2375"
docker context use wsl
```

Notes:
- Port 2375 has no authentication. It is bound to 127.0.0.1, so only this
  machine can reach it.
- Windows `docker.exe` is Docker Desktop's CLI. Do not start Docker Desktop.
- Bind mounts from `C:\` are slow. For speed, clone repos inside Ubuntu (`~/`).

## Start at every Windows login

WSL stops the distro when nothing uses it, and then nothing listens on port
2375. Start it at login and keep it alive.

1. `Win+R`, type `shell:startup`, Enter.
2. Create a shortcut (e.g. `pwsh-docker-start.lnk`) with this target:

```
pwsh.exe -WindowStyle Hidden -Command "Start-Process wsl.exe -WindowStyle Hidden -ArgumentList '-d Ubuntu-24.04 --exec sleep infinity'"
```

No admin rights needed.

## Check / troubleshoot

```powershell
wsl -l -v                                          # State should be Running
wsl -d Ubuntu-24.04 -- systemctl is-active docker  # should print active
docker ps                                          # should list containers
```

Error `dial tcp 127.0.0.1:2375: connectex: ... actively refused` means the
distro is stopped. Start it:

```powershell
Start-Process wsl.exe -WindowStyle Hidden -ArgumentList '-d Ubuntu-24.04 --exec sleep infinity'
```

Stop everything: `wsl --shutdown`.

## Podman alternative (not used)

Free too, but on Windows it also needs WSL2 (`podman machine`). Not needed
while Docker Engine works. One repo (`hr-document-split`) uses
`host.docker.internal`; Podman uses `host.containers.internal`.
