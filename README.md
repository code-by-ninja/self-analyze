# Aether Life OS

A local-first personal workspace for tasks, projects, goals, habits, calendar events, notes, focus sessions and weekly reviews.

## Run on Windows

Requirements: Node.js 22 LTS or a compatible current Node.js version.

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite (the default is `http://localhost:3000`).

## Local data and privacy

- A new installation starts with an empty workspace; no example activity is preloaded.
- Your workspace is saved in this browser's local storage on this device.
- Profile photos are resized to a 512px maximum edge and stored locally with your profile.
- Use **Settings → Export JSON Backup** regularly. Use **Import JSON Backup** to restore a backup.
- Data does not automatically sync across browsers or devices. Clearing browser site data can remove the local workspace.

## Production build

```powershell
npm run build
npm run preview
```

The production build output is written to `dist/`.
