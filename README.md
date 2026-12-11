# CodeFusion

A real-time collaborative code editor. Several people open the same room link and edit a shared multi-file project together, with live cursors, in-browser code execution, an HTML preview, chat and shared notes.

<!-- Live demo: add the link here once the v2 build is deployed -->
<!-- Screenshot: ![CodeFusion workspace](docs/screenshot.png) -->

**Stack:** React 18 · Vite · Monaco Editor · Yjs (CRDT) · y-monaco · Node.js · Express · ws

## Features

- **Conflict-free editing.** Every file is a Yjs `Y.Text`, bound to Monaco with `y-monaco`. Concurrent edits merge instead of overwriting each other.
- **Presence.** Names, colours and remote cursors travel over the Yjs Awareness protocol. You can follow a collaborator's cursor.
- **Multi-file workspace.** Create, rename, delete and download files. File metadata lives in a shared `Y.Map`.
- **Run code in the browser.** JavaScript runs in a sandboxed iframe (10 s timeout), TypeScript is transpiled by Monaco and then run the same way, and Python runs with Pyodide inside a Web Worker.
- **Live HTML preview.** Local CSS and JS files are inlined into a sandboxed iframe, with desktop, tablet and mobile widths.
- **Chat, shared console and Markdown notes,** all stored in the same room document. Notes are sanitized with DOMPurify.
- **Persistence.** Each room is saved to disk as a binary Yjs snapshot and restored when someone rejoins.
- Command palette (`Ctrl/Cmd + K`), run shortcut (`Ctrl/Cmd + Enter`), dark and light themes.

## Architecture

```
Browser A ─┐                         ┌─ Y.Doc per active room (in memory)
           ├─ WebSocket /collab/:id ─┤
Browser B ─┘   (Yjs sync + awareness) └─ snapshot → server/data/<room>.ydoc
```

The server is a single Node process. Express serves the built client and `GET /api/health`. The `ws` server shares the same HTTP server and accepts upgrades on `/collab/:roomId`, where room IDs must match `^[a-zA-Z0-9_-]{3,64}$`.

On first connection the server loads the room's snapshot from disk, or seeds starter files if there is none. Every Yjs update is broadcast to the other sockets in the room, and a save is scheduled with an 800 ms debounce. Snapshots are written to a temp file and then renamed, so a crash mid-write does not corrupt the previous one. When the last user leaves, the room is saved and evicted from memory after 60 s. A 30 s ping/pong heartbeat cleans up dead connections, and active rooms are saved on `SIGINT`/`SIGTERM`.

### Why Yjs instead of sending the whole file

The first version broadcast the full document on every change, so two people typing at once could overwrite each other's work. Yjs sends small incremental updates that merge deterministically, and the Awareness protocol keeps cursor data out of the document itself.

## Running locally

Requires Node.js 18.11+.

```bash
git clone https://github.com/SonamNarula/CodeFusion-a-collaborative-real-time-code-editor.git
cd CodeFusion-a-collaborative-real-time-code-editor
npm run setup   # installs root, server and client dependencies
npm run dev     # client on :5173, server on :3001
```

Open http://localhost:5173, create a room, then open the link in a second browser window.

Production build:

```bash
npm run build   # builds client/dist
npm start       # server serves the client and the WebSocket endpoint on one port
```

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3001` | HTTP + WebSocket port |
| `DATA_DIR` | `server/data` | Where room snapshots are stored |
| `VITE_COLLAB_URL` | same host `/collab` | Override the WebSocket URL for the client |

## Limitations

- No accounts. Anyone with a room link can join, so rooms are unlisted rather than private.
- One server process with local-disk snapshots, so it does not scale horizontally yet. Edits from the last ~800 ms can be lost on a hard crash.
- Code runs only in the user's browser. Nothing is executed on the server.
- No automated tests yet. The next step is Yjs convergence tests and a persistence round-trip test.
