# LAN Popup Messenger + Connect Four

ChatGPT Link: [https://chatgpt.com/share/68ff9fbb-3004-800c-b742-16df24bece2f](https://chatgpt.com/share/68ff9fbb-3004-800c-b742-16df24bece2f)

A tiny WebSocket relay (Node.js) and a single HTML client that combine a **LAN chat** with a synchronized **Connect Four** game. Rooms are supported. The first client in a room is **Red**, the second is **Yellow**, additional clients are **Spectators**.

## Features
- One small Node.js server (`ws` library) that relays chat and game packets.
- Plain HTML/CSS/JS client; opens in any modern browser on the same LAN.
- Rooms, roles, banners, and desktop notifications.
- Connect Four game logic with turn enforcement and reset.

## Quick start

```bash
git clone <your-repo-url>
cd lan-popup-messenger-connect4
npm install
npm start
# Server listens on ws://0.0.0.0:8080
```

Open `client.html` on two LAN machines. Enter `ws://<server-ip>:8080` and an optional room name. Connect both. The first is **Red** and moves first, the second is **Yellow**.

## Project layout
```
.
├── client.html   # Browser client: chat + Connect Four
├── server.js     # Node WebSocket relay with rooms and roles
└── package.json  # ws dependency and start script
```

## Configuration
- To change the listen port or host, run: `node server.js 0.0.0.0 9000`
- If your OS firewall is enabled, allow the chosen TCP port.

## Security
- Intended for trusted home LANs. There is no authentication by default.
- For broader networks, front with an authenticated reverse proxy or add a simple passphrase to messages.
- To serve over TLS, place the relay behind a TLS-terminating proxy and use `wss://` in the client URL.

## Troubleshooting
- **Client cannot connect**: confirm the URL is `ws://LAN-IP:PORT`, server is running, and firewall allows the port.
- **Everyone becomes Spectator**: Only two players get roles per room. Use a new room or disconnect a player.
- **Notifications do not show**: Click **Enable Notifications** and accept the prompt in the browser.

## License
Choose a license (MIT recommended). Create a `LICENSE` file or add one via GitHub UI.

## Acknowledgments
- `ws` – Fast, simple WebSocket library for Node.js.
