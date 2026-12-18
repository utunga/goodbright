# Kitty sync server

Syncs Kitty between your phone and laptop whenever both are on your Tailscale network.
The server runs on the laptop, keeps a merged copy of your lists in
`~/.kitty-sync/` (plus a dated copy for each of the last 30 days in
`backups/`), and nothing goes anywhere else.

Needs Node 18 or newer. There's nothing to install.

## Quick start (already set up and paired)

```sh
tailscale up                        # 1. start the VPN on the laptop
node kitty/server/kitty-sync.js     # 2. start the sync server (from the goodbright repo)
```

3. On the phone, open the Tailscale app and switch it on, then open Kitty. It
   syncs by itself; the pairing code the server prints is only for new devices.

To stop: Ctrl-C the server, then `tailscale down`.

If it isn't syncing:

- `tailscale status` should list the phone without "offline". If it says
  offline, Tailscale is off on the phone.
- `tailscale serve status` should show `/ proxy http://127.0.0.1:8787`, and
  the address to use. (While Tailscale is stopped it can say "No serve config"
  even though the config is still saved, so run `tailscale up` first.) If it's
  really missing, run `tailscale serve --bg 8787` again.
- If Kitty on the phone says "Can't reach the laptop":
  1. Open that address in the phone's browser, **the same browser Kitty is
     in**, and wait for "Kitty sync server … is running". It can be slow the
     first time.
  2. Close Kitty and reopen it. (It only retries every 30 seconds, and only
     while it's on screen, so it can be showing an old error.)
  3. If the browser asks to allow local network access for goodbright.nz,
     allow it.
- Don't unpair or re-pair to fix a connection error. Kitty says "Pair again"
  if that's really what's needed.
- `EADDRINUSE` when starting the server means one is already running. Use
  that one, or find it with `lsof -nP -iTCP:8787 -sTCP:LISTEN` and stop it.

First time on this laptop or phone? Do the one-time setup and pairing below.

## Why Tailscale

Kitty is served from `https://goodbright.nz`, and an https page may only talk
to a server with a certificate the phone trusts. Tailscale gives the laptop a
real HTTPS name (like `miles-macbook.tail1234.ts.net`) that works from the
phone whether you're on the same Wi-Fi or not, with nothing to install on the
phone except the Tailscale app. The sync server itself only listens on the
laptop (127.0.0.1); `tailscale serve` is the one door in, and only devices on
your tailnet can use it.

## One-time setup

1. Install Tailscale on the laptop and the phone (App Store / Play Store /
   tailscale.com/download) and sign in to the same account on both.
2. In the Tailscale admin console → **DNS**: make sure **MagicDNS** is on, and
   turn on **HTTPS Certificates**.
3. On the laptop, put HTTPS in front of the sync server. This persists across
   restarts:

   ```sh
   tailscale serve --bg 8787
   ```

   (On a Mac with the App Store version, the CLI is
   `/Applications/Tailscale.app/Contents/MacOS/Tailscale`.) It prints the
   address, e.g. `https://miles-macbook.tail1234.ts.net`.
4. Start the sync server (from the goodbright repo):

   ```sh
   node kitty/server/kitty-sync.js
   ```

   It prints that address and a pairing code valid for 10 minutes.
5. Check it from the phone: with Tailscale connected, open the address in the
   phone's browser. You should see "Kitty sync server … is running". The very
   first request can take a few seconds while Tailscale fetches the
   certificate.

## Pairing

**Pair the phone first.** The server starts empty, so the phone's lists go up
as they are with no questions asked.

In Kitty: menu ⋯ → **Sync with laptop** → enter the address and the code.

Type the address without `https://` if you like (e.g.
`miles-macbook.tail1234.ts.net`). Then pair Kitty in the laptop's browser the same way. Because the server
already has lists by then, Kitty asks what to do: **Use the synced lists here** (what you want when the
other device has the real lists) or **Merge in this device's lists too**.
Either way it saves a copy of that device's lists first (in localStorage,
`kitty.data.before-sync-…`).

If a pairing ever goes wrong, `node kitty/server/undo-pairing.js` shows (and
with `--apply`, undoes) what a device deleted on the server.

Restart the server to get a fresh code. Paired devices stay paired across
restarts. To unpair a device, delete its entry from `~/.kitty-sync/tokens.json`.

## Day to day

Leave the server running (or start it when you want to sync). Whenever Kitty
is open on a paired device, Tailscale is connected on it, and the laptop is
awake, changes flow both ways
within a second or so. The dot on the ⋯ button turns green after a successful
sync. Edits made while apart merge when you're next together:

- An edit on each side to different things: both kept.
- The same item edited on both: the later edit wins.
- Deleted on one side, edited on the other: the delete wins.
- The same text added on both: kept once.

## Options

```
--port 8787         port to listen on (match it in `tailscale serve`)
--data ~/.kitty-sync  where the lists, tokens and backups live
--name NAME         name shown in Kitty (default: the laptop's hostname)
--origin URL,URL    pages allowed to connect (default goodbright.nz)
--cert F --key F    serve HTTPS directly to the LAN with your own certificate
                    (e.g. from mkcert) instead of going through Tailscale
```

## Tests

```sh
node kitty/server/crdt.test.js
```
