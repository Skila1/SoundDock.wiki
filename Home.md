# SoundDock

Self-hosted music library and streaming. You bring the files. SoundDock does not provide catalogues, rip YouTube or Spotify, or bypass DRM.

Sign-in is Discord only. The administrator is the Discord user ID you set at install time.

## Guides

- [[Installation]]: one-click install, Discord OAuth, updates
- [[Extras]]: Discord bot, Cloudflare Tunnel, libraries, Redis, search, metrics
- [[Integration]]: REST API, API keys, OpenSubsonic, webhooks, Discord as a client
- [[FAQ]]

## Install

```bash
export SOUNDDOCK_IMAGE=ghcr.io/skila1/sounddock:latest
curl -fsSL https://raw.githubusercontent.com/Skila1/SoundDock/main/install.sh | sudo bash
```

Then open your public URL and continue with Discord.
