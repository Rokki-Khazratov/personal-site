# Personal portfolio

A React portfolio with project pages, ordered content blocks and a local editor.

Project records can contain text, galleries, video and PDF blocks. The page renders those blocks in their stored order, so the editor can rearrange a case without changing the React components.

## How it works

![Default content, React pages and browser-local editing overrides](docs/diagrams/architecture.png)

[Vector diagram](docs/diagrams/architecture.svg) · [Editable HTML](docs/diagrams/architecture.html)

## Run locally

```bash
npm install
npm run dev
```

Build and preview:

```bash
npm run build
npm run preview
```

## Editing content

Open `/#admin` to edit profile constants and project records. Saving changes writes to this browser's `localStorage`. Export JSON to keep a copy or move content to another browser; import it to restore that state.

The local editor does not publish changes to a shared backend. The current data contract is `{ constants, projects }` in `db/adminStore.js`.

## Stack and files

React · Vite · browser localStorage

## Production deployment

Pushing `main` runs `.github/workflows/deploy.yml`: it builds the site, uploads `dist/` to the directory currently served by Nginx at `khazratov.com`, checks the homepage, and sends a Telegram status message. A manual run is also available in GitHub Actions.

Configure these repository Actions secrets before the first run:

| Secret | Value |
| --- | --- |
| `DEPLOY_HOST` | Production VPS hostname or IP |
| `DEPLOY_USER` | SSH user with write access to `/opt/khazratov-personal/releases/first/` |
| `DEPLOY_SSH_KEY` | Private key for that SSH user |
| `DEPLOY_KNOWN_HOSTS` | Verified SSH host key line for the VPS |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token for notifications |
| `TELEGRAM_CHAT_ID` | Destination chat ID |

Keep the SSH key and Telegram token in GitHub Actions secrets, never in the repository. The upload directory matches the Nginx `root` shown in the deployment handoff; update the workflow if that server configuration changes. Case images and diagrams are copied into `public/case-assets/` from the public `portfolio-case-studies` repository, so they ship with the site.

| File | Content |
| --- | --- |
| `db/siteSettings.js` | Profile fields and contact links |
| `db/projects.js` | Projects and ordered content blocks |
| `db/adminStore.js` | Load, save and import/export behaviour |
| `data.js` | Experience and stack entries |
