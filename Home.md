# SoundDock

**Your music. Your server. Your way.**

SoundDock is an open-source, self-hosted music platform for organising, streaming and integrating your own music library. The web player and Discord worker are first-party clients of the same API. You bring the files. SoundDock does not provide catalogues, rip YouTube or Spotify, or bypass DRM.

```bash
export SD_IMAGE=ghcr.io/skila1/sounddock:latest
curl -fsSL https://raw.githubusercontent.com/Skila1/SoundDock/main/install.sh | sudo bash
```

Then open your public URL. Discord sign-in is optional. If you skip it, create the first administrator in the browser.

## Guides

- [[Installation]]: one-click install, Discord optional, updates
- [[Extras]]: Discord bot, Cloudflare Tunnel, libraries, Redis, search, metrics
- [[Integration]]: REST API, API keys, OpenSubsonic, webhooks, Discord as a client
- [[FAQ]]
