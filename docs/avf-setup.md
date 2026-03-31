# AVF Setup Guide — Linux on Android (no root required)

## Prerequisites

- Pixel 7 (or any device with Android 15+ and AVF support)
- Working internet connection

## Step 1: Enable Developer Options

1. Settings → About Phone → tap "Build number" 7 times
2. Go back → System → Developer Options

## Step 2: Enable Linux Terminal

1. Developer Options → scroll to "Linux development environment"
2. Toggle ON
3. System will download a Debian VM image (~500MB)
4. Once done, a "Terminal" app appears in your app drawer

## Step 3: First Boot

Open the Terminal app. You'll get a Debian shell:

```bash
$ uname -a
Linux localhost 6.1.x-android... aarch64 GNU/Linux

$ cat /etc/debian_version
12.x
```

## Step 4: Install OpenClaw

```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Install Node.js 22
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Verify
node --version  # v22.x.x
npm --version   # 10.x.x

# Install OpenClaw
npm i -g openclaw

# Configure
openclaw init

# Start gateway
openclaw gateway start
```

## Step 5: Network Access

The AVF VM shares the Android host's network:
- WiFi → VM gets internet automatically
- 5G cellular → same, transparent to the VM
- Port forwarding: Android host can forward ports to the VM

To access the gateway from another device on the same network:

```bash
# Inside VM
openclaw gateway start --bind 0.0.0.0:3000
```

Then from your laptop: `http://<phone-ip>:3000`

## Step 6: Persistent Services

The VM shuts down when the Terminal app is closed. To keep it running:

1. Android Settings → Apps → Terminal → Battery → "Unrestricted"
2. Keep a tmux session inside the VM:

```bash
sudo apt install tmux
tmux new-session -d -s openclaw "openclaw gateway start"
```

## Tips

- **File sharing**: Android's /sdcard is accessible inside the VM
- **Memory**: AVF dynamically balances RAM between Android and VM
- **Disk**: VM disk grows as needed (default ~10GB, expandable)
- **GUI apps**: Install a VNC server + KDE Plasma for full desktop (optional)

## Troubleshooting

| Issue | Fix |
|-------|-----|
| "Linux terminal" not in Developer Options | Device doesn't support AVF; needs Android 15+ on supported hardware |
| VM won't start | Reboot phone, try again; check free storage (>2GB needed) |
| No network in VM | Toggle airplane mode on/off on Android |
| Node.js install fails | Check `arch` — must be `aarch64`; use NodeSource arm64 repo |
