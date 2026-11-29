# Orbit

A console-style home for Roblox on Windows: full-screen game art, a row of game cards,
generated ambient music, controller support, a live server browser with private servers,
and a light reskin of the official client. Everyone using Orbit gets an Orbit badge that
other Orbit players see, and Discord shows "Playing Orbit" with the game you're in.
Games always run in the official Roblox player.

For the holidays Orbit wears a Christmas theme: snow, lights along the top bar, a Santa hat on
Orbit and a Christmas icon, with twelve classic carols played live by Orbit (no recordings: the
tunes are public domain and the arrangements are Orbit's own). Settings → Appearance → Christmas
theme switches it off (or on again).

Orbit is an unofficial fan project. It isn't affiliated with Roblox Corporation.

## Download

Get **Orbit-&lt;version&gt;-windows.zip** from the [latest release](https://github.com/idkhonestly-maker/orbit/releases/latest),
unzip it anywhere, and run `Orbit.exe`.

- Windows SmartScreen warns because the app isn't code-signed: **More info → Run anyway**.
- PCs with **Smart App Control** turned on block every unsigned app, Orbit included. It only
  runs there with Smart App Control off (Windows Security → App & browser control).
- `README.txt` inside the zip covers sign-in, controls and removal.

## Android

No PC? **Orbit-&lt;version&gt;-android.apk** on the same release page is Orbit for Android phones
(Android 8 or newer), held sideways.

1. On the phone, open the [latest release](https://github.com/idkhonestly-maker/orbit/releases/latest)
   and tap **Orbit-&lt;version&gt;-android.apk** under Assets.
2. Open the download. Android asks whether your browser may install apps: allow it (once), then
   tap **Install**. If Google Play Protect says it doesn't recognise the developer, tap
   **More details → Install anyway**.
3. Games open in the **Roblox app**, so the phone needs that too (Play Store). Without it, Play
   takes you to its Play Store page.

Sign in opens Roblox's own login page inside the app; the login cookie stays in the app's private
storage on the phone. Swipe the row of games to move along it, tap to open, and use the phone's
Back button to go back. When a new Orbit is out, the app says so in Settings with a Download
button; installing it keeps your sign-in and settings.

## Updates

Orbit 1.0.2 and newer update themselves from this page's releases. Orbit downloads
`latest.json`, checks its Ed25519 signature against the public key built into the app,
then downloads that version's code (`.orbitpack`) and checks its SHA-256 before using
it. Anything unsigned or changed is refused. A new version runs the next time Orbit
opens. If it fails to start twice, Orbit goes back to the previous one. You can turn
updates off in Settings → System.

The Android app checks the same signed `latest.json` and offers that release's APK. Android
installs it over the old one only if it carries the same signing certificate as the first.

## What it talks to

- `roblox.com` and `rbxcdn.com`: the same web APIs and image servers the Roblox website uses.
- This repository: updates, plus announcements, badges and bans (small files signed like updates).
- Orbit's badge server, `orbit-badges.orbit-badges.workers.dev` (Cloudflare): Orbit tells it the
  signed-in Roblox account uses Orbit, and once a minute while Orbit is open that it's online, and
  asks which friends use Orbit and have it open (the Orbit badge and "In Orbit"). It stores only a
  SHA-256 hash of the account number and when it last heard from it, never names. Players who
  don't open Orbit for 60 days drop off. Settings → System → Show me online in Orbit turns the
  online part off.
- Discord, only on your own PC (Discord's local connection), for "Playing Orbit". Settings →
  System → Show Orbit on Discord turns it off.
- The Android app talks to the same places, except Discord. It says it's online only while it's
  on screen.

Nothing else: no ads or tracking.
