<div align="center">

<img src="docs/banner.svg" alt="Mobile Gyro Games" width="100%"/>

<br/><br/>

![TypeScript](https://img.shields.io/badge/TypeScript-React_19-3178C6?logo=typescript&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-react--three--fiber-000000?logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Node](https://img.shields.io/badge/Node-socket.io_4-339933?logo=nodedotjs&logoColor=white)
![Kotlin](https://img.shields.io/badge/Android-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![60 Hz](https://img.shields.io/badge/motion-60_Hz-22c55e)
![0 assets](https://img.shields.io/badge/asset_files-0-ff5a7a)

**Turn every phone in the room into a motion controller for the big screen.**
<br/>No app to install. Scan a QR code, point, swing, spray or tilt your phone, and play.

</div>

---

## ✨ What it looks like

<table>
<tr>
<td width="50%">
<img src="docs/demo-knife.gif" alt="Knife Throw: four players throwing knives at a spinning target" width="100%"/>
<p align="center"><b>Knife Throw</b>: aim with your phone, tap Throw. Hit a stuck knife and it clangs off.</p>
</td>
<td width="50%">
<img src="docs/demo-slice.gif" alt="Slice Fruits: phones swung like blades slicing fruit" width="100%"/>
<p align="center"><b>Slice Fruits</b>: your phone is the blade. Chain combos, dodge the bombs.</p>
</td>
</tr>
<tr>
<td width="50%">
<img src="docs/demo-graffiti.gif" alt="Graffiti Wall: four spray cans painting a brick wall, then a time-lapse" width="100%"/>
<p align="center"><b>Graffiti Wall</b>: your phone is a spray can. Twist it for a fatter line.</p>
</td>
<td width="50%">
<img src="docs/demo-marble.gif" alt="Marble Race: five glass marbles racing round a floating course" width="100%"/>
<p align="center"><b>Marble Race</b>: hold it flat like a tray, tilt to roll, tap to jump.</p>
</td>
</tr>
</table>

<p align="center"><img src="docs/shot-phone.png" alt="The phone controller: join screen, lobby, Knife Throw and Marble Race layouts" width="100%"/></p>
<p align="center"><sub>What the players see: one big button per game, their colour, score and rank. The phone page is plain HTML served by the relay, so a QR code is all it takes.</sub></p>

---

## 🧠 How it works

The display opens a session and shows a QR code. A phone scans it and streams its
**fused orientation quaternion** 60 times a second to a small Node relay, which
forwards it to the display. A shared SDK turns each quaternion into a stable screen
pointer (or a tilt, for the marble game) that the games read every frame.

```mermaid
flowchart LR
    A["📱 Phone browser<br/>RelativeOrientationSensor /<br/>deviceorientation · 60 Hz"] -->|wss| C
    B["🤖 Android app (Kotlin)<br/>game rotation vector · 200 Hz<br/>+ compass drift correction"] -->|ws| C
    C["🔀 Relay<br/>Node · Express · socket.io<br/>sessions · seats · device registry"] -->|ws| D
    D["🎯 Display SDK<br/>origin · calibration ·<br/>smoothing → pointer / tilt"] --> E
    E["🎮 Games<br/>React 19 + three.js<br/>(react-three-fiber)"]
```

<details>
<summary><b>🔬 The interesting engineering bits (click to expand)</b></summary>
<br/>

- **The browser is the controller.** Chrome on Android exposes `RelativeOrientationSensor`
  (Android's fused gyro + accelerometer "game rotation vector"), and iPhones fuse the same
  through Core Motion. That's the same sensor fusion a native app gets, with no install step,
  and at events every install step loses players.
- **Quaternions end to end.** Phones send raw orientation quaternions and nothing else. The
  maths runs on the display: an origin set when the player first points at the screen,
  calibrated angle ↔ screen mapping, then per-player smoothing that stays steady while the
  hand is still and still responds instantly to a real swing.
- **Calibrate once per venue.** A six-step calibration screen sets the screen size, origin and
  left/right and up/down angles, with live telemetry: send rate, lost frames, jitter, round
  trip, a 3D phone mirror and rotation graphs. Every phone that ever joined is remembered, with
  its own name, sensitivity and trim.
- **Built for real rooms.** Each screen opens its own session and QR code, so several screens
  can run side by side. Players can join mid-round. A dropped phone keeps its seat for 60 s and
  rejoins automatically. The screen stays awake while playing.
- **A native app on the same protocol.** The Kotlin app reads sensors at 200 Hz and eases the
  gyro's heading drift towards the compass. It only does that while the magnetic field is
  Earth-strength and steady, so a speaker or steel beam can't drag the pointer. The display
  can't tell the app and the browser apart.
- **Zero asset files.** There isn't a single image, model or audio file in the games. Every
  texture (wood, bricks, fruit skins, swirl glass, clouds) is painted on a canvas at load. All
  geometry is procedural, and every sound effect and music loop is synthesised live with the
  Web Audio API.
- **Real physics for the marble race.** A custom fixed-substep simulation covers rails in track
  space, ramps, jumps, holes, bumpers, a spinning sweeper, pushers and marble-on-marble impulses.
  The course is a spline with obstacles placed along it. Computer drivers race it in the lobby
  demo, and they were used to stress-test the course with simulated races before any human
  touched it.

</details>

<details>
<summary><b>📡 The protocol (click to expand)</b></summary>
<br/>

Everything is socket.io events with a typed contract. A phone (browser or app) joins
with the code from the QR, then streams motion:

```jsonc
// phone → relay
{"event": "controller:join",   "code": "K7QM", "device": {"deviceId": "…", "sensor": "RelativeOrientationSensor"}}
{"event": "controller:motion", "q": [0.71, 0.0, 0.0, 0.71], "t": 1760000000000, "s": 4211}
{"event": "controller:action", "type": "press", "data": {"id": "throw"}}

// display → phone (through the relay)
{"type": "score",   "data": {"score": 205, "rank": 1, "of": 4, "label": "Lap 2/3"}}
{"type": "vibrate", "data": [40, 30, 40]}
```

A game declares its phone layout (icon, hint, buttons) when it opens a session, and the phone
page re-skins itself to match. Adding a game means writing a scene plus a `GameEngine` config.
The lobby, QR code, ready checks, countdown, live ranked scoreboard, podium and rematch come
from the shared game kit.

</details>

---

## 🎮 The games

| | Game | What happens |
| --- | --- | --- |
| 🔪 | **Knife Throw** | A spinning wooden target. Aim with your phone and tap Throw. Bullseyes and apples score big, balloons drift past for bonus points, 3 hits in a row build a streak, and hitting a stuck knife sends yours clanging off and ends the streak. |
| 🍉 | **Slice Fruits** | Your phone is a blade: swing it through the air to slice fruit flying up the screen. 3+ fruit in one swing is a combo, golden fruit sets off a frenzy, and slicing a bomb costs 50 points and stuns your blade. |
| 🎨 | **Graffiti Wall** | Your phone is a spray can: hold Spray to paint, twist your wrist for a fatter line, tap Next colour to shake in a new one. The wall you cover is your score, so paint over your rivals. Every round ends with a time-lapse of the mural, which is saved automatically. |
| 🔮 | **Marble Race** | Your phone is a tray: hold it flat and tilt to roll a glass marble round a wooden course floating above sunset clouds. Boost pads, a ramp over a gap, holes, pinball bumpers, a sweeper and pushers. Bump rivals off the edge. The first one home cuts the clock to 20 s. |

<table>
<tr>
<td width="25%"><img src="docs/shot-lobby.png" alt="Lobby with QR code and five ready players" width="100%"/></td>
<td width="25%"><img src="docs/shot-slice.png" alt="Slice Fruits final rush" width="100%"/></td>
<td width="25%"><img src="docs/shot-graffiti.png" alt="Finished graffiti mural" width="100%"/></td>
<td width="25%"><img src="docs/shot-podium.png" alt="Podium after a round" width="100%"/></td>
</tr>
<tr>
<td align="center"><sub>scan to join</sub></td>
<td align="center"><sub>final rush</sub></td>
<td align="center"><sub>the mural</sub></td>
<td align="center"><sub>podium</sub></td>
</tr>
</table>

Every round runs the same way: scan → point at the screen and hold still (that's your recenter)
→ 3-2-1 → timed round with a live ranked scoreboard → podium → rematch. Up to 5 players per
screen by default, changeable live from the debug screen along with round length, difficulty
and volume.

<p align="center"><img src="docs/shot-calibrate.png" alt="Calibration and debug screen with live phone telemetry" width="90%"/></p>
<p align="center"><sub>The calibration &amp; debug screen: live data from the selected phone on the left, the six calibration steps on the right.</sub></p>

---

## 🚀 Running it

```bash
# 1 · the relay: serves the phone page, sessions, device registry
cd backend && npm install && npm run dev        # display :8810 · phones https :8811

# 2 · the games
cd frontend && npm install && npm run dev       # http://localhost:5173

# no phone handy? add fake players to the code shown on screen:
cd backend && npm run simulate -- K7QM 3
```

Open a game (`/play/knife`, `/play/slice`, `/play/graffiti`, `/play/marble`) on the big screen
and scan the QR code with a phone on the same Wi-Fi. Run `/calibrate` once per venue.

<details>
<summary><b>🔐 HTTPS, the one thing to plan per event (click to expand)</b></summary>
<br/>

Browsers only expose motion sensors to secure pages, on both iPhone and Android.

| Setup | Phone experience | When |
| --- | --- | --- |
| Self-signed for the LAN (default) | One "not private" warning to click through | Development, staff-run demos |
| mkcert certificate | No warning on phones with the root CA installed | Your own test phones |
| Real domain (cloud relay or Cloudflare Tunnel) | Clean, works on 4G/5G too | Public events |
| Android app | Plain socket, no certificate at all | Kiosks, staff phones |

</details>

---

## 🧩 Stack

**Phones** · vanilla JS page served by the relay (Generic Sensor API / `deviceorientation`, Wake Lock, vibration) · native **Android** app in Kotlin (200 Hz sensors, gyro + compass fusion, ZXing QR scanner, socket.io client)

**Relay** · Node · TypeScript · Express · socket.io · zod · self-signed TLS for LAN IPs · JSON-file stores for calibration, devices and game settings · 47-check end-to-end smoke test

**Games** · React 19 · TypeScript · Vite 8 · Tailwind 4 · Motion · three.js through react-three-fiber + drei + postprocessing (bloom, vignette, ACES) · custom shaders · Web Audio synthesis · ~22k lines of TypeScript and Kotlin

---

<div align="center">
<sub>Built for events and installations: one big screen, a room full of phones, and nothing to install.</sub>
</div>
