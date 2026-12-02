# Classroom QR Queue

A single-file, zero-configuration old-timey DMV ticketing and live classroom queue (`index.html`). Print one permanent QR poster, let students scan to pull a numbered ticket from their phones, and tick students off live from a teacher desk or tablet.

## Features

- **Teacher Desk (`index.html`)**:
  - First-boot setup prompt for Teacher / Class Name and Room Code (auto-suggested from the name and editable anytime).
  - Vintage LED **NOW SERVING** counter, big **Next / Done** button, individual **Done / Call / Remove** row actions, walk-up student quick-add, **Pause Line**, optional Web Audio desk bell, and **Reset to #01**.
  - Built-in **Printable QR Poster** (pure-JS vector SVG QR generator, zero external QR APIs) and **Tablet QR** pairing modal.
- **Teacher Tablet View (`?room=<CODE>&tablet=1`)**:
  - Clean single-column DMV companion view displaying **Now Serving**, a large **Mark as Done** button, and **Up Next** with one-tap **Done** buttons synced live with the desk and students.
- **Student Pull-a-Ticket View (`?room=<CODE>`)**:
  - Simple name entry form and perforated paper ticket stub showing the student's number, **Now Serving**, people ahead in line, and turn alerts.
- **Zero-Config Live Sync & LAN IP Detection**:
  - Syncs concurrently across `BroadcastChannel`, PeerJS WebRTC, and MQTT over WSS (`broker.emqx.io` / `broker.hivemq.com` failover), with boot-time LAN IP auto-detection for local hosting.

## Quick Start

- **Static hosting (recommended for phones & tablets)**: Upload `index.html` to GitHub Pages, Netlify Drop, or Cloudflare Pages, open it on your teacher device, and tap **Print QR Poster**.
- **Local Wi-Fi server**: Serve `index.html` over HTTP on your local network; on `localhost` / `127.0.0.1`, QR URLs automatically detect and use your device's LAN IP when available.

## License

Free for **personal, educational, and non-commercial use**. Commercial use requires prior written permission and a commercial license — see [LICENSE](./LICENSE) or contact `gavish125@gmail.com` / [@yashTheBabyDragon](https://github.com/yashTheBabyDragon).
