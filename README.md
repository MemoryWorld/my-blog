# Personal Blog / Site Snapshot

This is a lightweight personal-site deployment snapshot. It contains a static HTML page plus Docker Compose and Cloudflared configuration used for exposing the site.

## Files

- `personal-site.html`: static personal site page.
- `docker-compose.yml`: local deployment entry.
- `cloudflared-config.yml`: Cloudflare Tunnel configuration template.
- `CLAUDE.md`: historical project notes.

## Local Preview

Open `personal-site.html` directly in a browser, or serve the directory with any static file server:

```bash
python3 -m http.server 8080
```

## Deployment Notes

The original 5090 copy contained a downloaded `cloudflared.deb`; that package is intentionally not tracked. Install Cloudflared from the official release channel when deploying.

## Resume Angle

Use this as supporting evidence for lightweight personal-site deployment and Cloudflare Tunnel familiarity, not as a core AI infrastructure project.
