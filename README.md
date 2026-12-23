# Omni: Tournament & League Manager

**A web app for creating and running football-style tournaments and leagues: set up teams and squads, play through fixtures, and manage transfers, all in the browser.**

🏆 **Live Demo:** [omni-production-ae54e0f8.up.railway.app](https://omni-production-ae54e0f8.up.railway.app)

Omni (Turnuva & Lig Yöneticisi Pro) lets you set up a tournament or league in a few steps, define teams and their squads, and follow standings and matches through the season, with transfers, facilities, and automatic season calendars built in.

## Features

- **Three competition formats:** League, Knockout, and Group tournament, with configurable team counts (e.g. 8, 16, 32), rounds, and points for win/draw/loss.
- **Teams and squads:** define teams, edit 32-player starting squads, and keep a saved team pool for reuse.
- **Transfer center:** buy and sell players between teams, plus facility upgrades that affect team progress.
- **Player development (GEN):** automatic (age + facilities) or manual rating management.
- **Season tools:** automatic season calendar, end-of-season screen, and new seasons with the same or different teams.
- **Sharing, backup, and restore:** share tournaments with other accounts and back up or restore saved data.
- **Accounts:** registration with email verification, login, password reset, and optional two-factor authentication (TOTP).
- **Online hub:** online leagues, a pack shop, player club, and player market, with role-based moderation and an admin panel.
- **7 languages:** Turkish, English, Spanish, Russian, Dutch, German, and Azerbaijani, plus selectable country themes.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Node.js (22.5+), plain `node:http` server |
| Frontend | Single-page HTML/CSS/JavaScript app (`tour-maker.html`) |
| Database | SQLite locally, or Turso (libSQL) in the cloud via `@libsql/client` |
| Email | Nodemailer (SMTP) or the Brevo transactional email API |
| Security | scrypt password hashing, session cookies, TOTP 2FA, rate limiting |
| Deployment | Render (`render.yaml`) + Turso |
| Testing | Node.js built-in test runner (`node --test`) |

## Run Locally

```bash
git clone https://github.com/tensai-61/omni.git
cd omni
npm install
cp .env.example .env
npm start
```

The app opens at [http://127.0.0.1:3000](http://127.0.0.1:3000) by default. If `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` are both set, data is stored in Turso; otherwise a local SQLite file is used. Environment variable names are listed in [`.env.example`](.env.example).

Behind a reverse proxy, set `TRUST_PROXY=1`. Cloud deployment steps are in [DEPLOY.md](DEPLOY.md).

Run the tests with:

```bash
npm test
```

## License

See [LICENSE](LICENSE). The software belongs to WTS STUDIOS; see the license for permitted use.

---

**Built by WTS STUDIOS.**
