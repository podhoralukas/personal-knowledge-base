---
status: accepted
date: 2026-12-30
---
# The knowledge base runs on a VPS behind Cloudflare Access, which is the login for people and programs alike

The Owner wants to reach the knowledge base from any device, and to write a Thought from a phone. So it moves to a small VPS that opens no web port: a Cloudflare Tunnel carries two addresses to it, one for people and one for programs, and Cloudflare Access stands in front of both.

- **People** (browser, phone) sign in with Google at Access.
- **Programs** (the browser extension, agents over MCP) cannot click through a Google login, so each device has its own Access service token.

Access signs every request it lets through. The app checks that signature and its audience itself, then looks up the Owner: by the email for a person, by the service token's id for a device. A request that gets around Access, or an Access policy left too wide, still opens nothing. The app issues and stores no tokens; a lost device is cut off by turning off its service token in Cloudflare.

The server shares its machine with another private app of the Owner's, to keep the cost down. This app's containers have memory limits, so that running out of memory restarts this app and not the other one. There is one environment, prod: an image is tried on the Owner's computer with mock data, and the same image is then deployed.

**Considered:** a separate server for this app (recommended, because a break-in to one app would then not reach the other; not taken because of the cost); a token per device issued by the app, on top of the service token (a second token system to build, for little gain, since a device would hold both secrets side by side); one service token shared by all devices (revoking it cuts off every device at once); a staging copy on the server (too much for its memory).
**Consequences:** the app depends on Cloudflare for its login, and Cloudflare decrypts every request at its edge; the host holds the disk. Service tokens expire, after a year by default, and have to be renewed. A device for another Owner is also set up by the administrator. Cloudflare's docs say the signed token comes with all authenticated requests but do not name the header for service tokens, so that is checked first when the hosting work starts. Once the Owner's data has moved, the server holds the only real copy; the Owner's computer keeps a development copy with mock data. Until the move, the code still runs on the Owner's computer with a single `API_TOKEN`, which stays as the login of local copies.
