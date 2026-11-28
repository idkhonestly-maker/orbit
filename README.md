# Orbit

A console-style home for Roblox on Windows: full-screen game art, a row of game cards,
generated ambient music, controller support, a live server browser with private servers,
and a light reskin of the official client. Everyone using Orbit gets an Orbit badge that
other Orbit players see, and Discord shows "Playing Orbit" with the game you're in.
Games always run in the official Roblox player.

Orbit is an unofficial fan project. It isn't affiliated with Roblox Corporation.

## Download

Get **Orbit-&lt;version&gt;-windows.zip** from the [latest release](https://github.com/idkhonestly-maker/orbit/releases/latest),
unzip it anywhere, and run `Orbit.exe`.

- Windows SmartScreen warns because the app isn't code-signed: **More info → Run anyway**.
- PCs with **Smart App Control** turned on block every unsigned app, Orbit included. It only
  runs there with Smart App Control off (Windows Security → App & browser control).
- `README.txt` inside the zip covers sign-in, controls and removal.

## Updates

Orbit 1.0.2 and newer update themselves from this page's releases. Orbit downloads
`latest.json`, checks its Ed25519 signature against the public key built into the app,
then downloads that version's code (`.orbitpack`) and checks its SHA-256 before using
it. Anything unsigned or changed is refused. A new version runs the next time Orbit
opens. If it fails to start twice, Orbit goes back to the previous one. You can turn
updates off in Settings → System.

## What it talks to

- `roblox.com` and `rbxcdn.com`: the same web APIs and image servers the Roblox website uses.
- This repository: updates, plus announcements, badges and bans (small files signed like updates).
- Orbit's badge server, `orbit-badges.orbit-badges.workers.dev` (Cloudflare): Orbit tells it the
  signed-in Roblox account uses Orbit and asks which friends do, for the Orbit badge. It stores
  only a SHA-256 hash of the account number and when it was last seen, never names. Players who
  don't open Orbit for 60 days drop off.
- Discord, only on your own PC (Discord's local connection), for "Playing Orbit". Settings →
  System → Show Orbit on Discord turns it off.

Nothing else: no ads or tracking.
