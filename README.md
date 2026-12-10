# social-media-fix-discord-bot

Discord bot that reposts Instagram and TikTok links through embed-fixing proxies.

- Config: set `DISCORD_TOKEN` (Heroku config var, or `.env` locally)
- Run locally: `pip install -r requirements.txt && python SocialFix.py`
- Heroku: runs as a `worker` dyno (see `Procfile`); turn off any `web` dyno
- Proxy list lives in `INSTAGRAM_PROXIES` in `SocialFix.py`
