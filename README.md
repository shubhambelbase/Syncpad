# SyncPad

Serverless peer-to-peer collaborative notepad, code pastebin, and file sharer running directly in the browser over WebRTC, with zero database storage and transient `sessionStorage`.

**Live Demo:** [syncnotepad.netlify.app](https://syncnotepad.netlify.app/)

## How It Works

SyncPad uses PeerJS WebRTC data channels in a star topology:

- **Host node:** Opens a 4-digit room via PeerJS signaling, approves or denies incoming peer requests, broadcasts document updates, and controls edit locks or peer kicks.
- **Guest nodes:** Connect directly to the host over WebRTC data channels. Edits, syntax language selection, filenames, chat messages, and chunked files (up to 20 MB) flow between peers without a backend database.
- **Local state:** Document content and room recovery state stay in transient `sessionStorage` and are cleared when the session ends or the tab closes.

## Features

- **4-Digit Room Codes & Invite Links:** Start or join rooms with a 4-digit numeric code or `?join=XXXX` URL.
- **Host Approval, Lock & Kick Controls:** Review incoming peer requests, toggle guest read-only lock, view active collaborators, and disconnect peers.
- **Live Syntax Highlighting:** Supports 19 languages via PrismJS with synchronized language and filename selection.
- **Peer-to-Peer Chat & Chunked File Sharing:** Sidebar chat with drag-and-drop file sharing up to 20 MB transferred in 64 KB chunks.
- **Light & Dark Modes:** System preference detection with manual theme toggle persisted in `localStorage`.

## Architecture

```mermaid
flowchart LR
    Signaling["PeerJS Signaling Server"]

    subgraph Session["Star Network (P2P Session)"]
        Host["Host Node (Owner)"]
        GuestA["Guest A"]
        GuestB["Guest B"]
        GuestC["Guest C"]

        Host <-->|WebRTC DataChannel| GuestA
        Host <-->|WebRTC DataChannel| GuestB
        Host <-->|WebRTC DataChannel| GuestC
    end

    Host -.->|Initial registration| Signaling
    GuestA -.->|Join handshake| Signaling
```

## Stack

- **WebRTC (`PeerJS`):** Peer-to-peer signaling and encrypted data channels.
- **PrismJS:** Client-side syntax highlighting.
- **Static HTML, CSS & Vanilla JavaScript:** Single zero-build `index.html` entrypoint deployable to Cloudflare Workers Static Assets, Netlify, or GitHub Pages.

## Running Locally

Because WebRTC and browser Clipboard APIs require a secure context (`https://` or `localhost`), serve locally over `localhost`:

```bash
git clone https://github.com/shubhambelbase/Syncpad.git
cd Syncpad
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` in two tabs or browsers to test Host and Guest sessions.

## Contributing

1. Fork the repository (`https://github.com/shubhambelbase/Syncpad`).
2. Create a feature branch (`git checkout -b feature/your-change`).
3. Commit your changes and open a Pull Request.
