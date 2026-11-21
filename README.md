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

| File | Content |
| --- | --- |
| `db/siteSettings.js` | Profile fields and contact links |
| `db/projects.js` | Projects and ordered content blocks |
| `db/adminStore.js` | Load, save and import/export behaviour |
| `data.js` | Experience and stack entries |
