# AirMultiLocks

Automatically syncs your Airbnb guest codes to all your door locks — no manual copying, no missed doors.

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/lYEcJN)

## How it works

Airbnb manages codes on your primary lock. AirMultiLocks reads those codes every 15 minutes and copies them to every other door you've configured.

## Deploy in 3 steps

1. **Click the button above** — Railway creates a free service for you automatically.
2. **Visit your Railway URL** — the setup wizard walks you through connecting your locks (takes about 2 minutes).
3. **Save your configuration variables** — the wizard shows you which values to paste into Railway so your settings survive future updates.

## Requirements

- A [Seam](https://seam.co) account (free — supports up to 3 devices)
- Smart locks supported by Seam (Yale, Schlage, August, Kwikset, and others)
- A [Railway](https://railway.app) account (free tier works)

## Security

- **Admin password** — AirMultiLocks is protected by a password you set during setup. Use a strong, unique password. Anyone with it can change your lock configuration.
- **Keep your Railway URL private** — your dashboard is publicly reachable at your Railway URL. Don't share it. The password protects the app, but there's no need to advertise the URL.
- **Protect your configuration variables** — the `ML_*` variables in Railway contain your Seam API key and password hash. Treat them like passwords: don't paste them into chat, email, or screenshots.
- **Seam API key** — if you believe your Seam API key has been compromised, revoke it in the [Seam console](https://console.seam.co) and run the setup wizard again with a new key.
- **Sessions expire** — login sessions expire automatically. If you share a computer, log out when you're done.
