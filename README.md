<p align="center">
  <img src="images/desk.jpg" width="380" alt="The Miku PC: a water-cooled ROG x Hatsune Miku build with a 5-inch screen in the case">
</p>

<h1 align="center">Miku PC: the Linux apps I built with Claude</h1>

<p align="center">
  Over 15 desktop apps and services, written in about two weeks, so my gaming PC could leave Windows without losing anything.<br>
  <b>This is a showcase, not a download.</b> Every app is made for this one machine and its hardware.
</p>

---

## The story

My gaming PC is a ROG x Hatsune Miku build: Ryzen 9 9950X3D, RTX 5090 on a custom water loop, a 5-inch screen inside
the case, a Stream Deck, a Blackmagic ATEM Mini Pro and a PTZ camera on the desk. On Windows it ran on a pile of
vendor apps: Voicemeeter Banana for audio, the case screen's own app, RGB software, Logitech G Hub, ATEM Software Control.

In November 2026 I moved it to **CachyOS** (Arch-based, KDE Plasma) and kept Windows only for anti-cheat games and VR.
Almost none of those apps exist on Linux. So I designed the replacements and built them with **Claude Code**:
I decided what each app should do, how it should look and what it must never do. Claude wrote the code, tested it and
had separate review agents check it before I used it.

All of them share one look, the same as my homelab dashboard: dark glass, neon purple, cyan and pink, with a Miku theme.

<p align="center"><img src="images/launcher.png" width="640" alt="Miku Apps launcher: one tile per app"></p>
<p align="center"><sub><b>Miku Apps</b>: one taskbar button (or a shortcut) opens every app as a tile. Number keys start them, Esc closes it.</sub></p>

---

## Contents

| App | Replaces | What it does |
|---|---|---|
| [Miku Mixer](#miku-mixer) | Voicemeeter Banana | Virtual audio mixer: mic strips, buses, routing, per-app volume |
| [Miku RGB](#miku-rgb) | Vendor RGB apps | Lighting that reacts to the PC: pump alarm, heat, mic mute, music |
| [Miku Fans + pump guard](#miku-fans--the-pump-guard) | BIOS / vendor fan apps | Fan and pump curves for a custom loop, plus a safety service |
| [Miku CPU](#miku-cpu) | Task Manager | CPU and GPU monitor with per-thread V-Cache view and program list |
| [Miku Screen](#miku-screen) | TURZX case screen app | Driver and control app for the 5" screen inside the case |
| [Miku Cam](#miku-cam) | AVer PTZApp | PTZ camera control, presets, recording, face tracking |
| [Miku ATEM](#miku-atem) | ATEM Software Control | Full control panel for the ATEM Mini Pro video switcher |
| [Miku Deck](#miku-deck) | Elgato Stream Deck app | Stream Deck editor with live gauges and my own plugin |
| [Miku Mouse & Keyboard](#miku-mouse--keyboard) | Logitech G Hub | DPI, profiles, button remaps and lights for my mice and keyboard |
| [Miku Phone](#miku-phone) | Phone Link | Take phone calls on the PC over Bluetooth |
| [Miku VPN](#miku-vpn) | AirVPN / Mullvad apps | One-button VPN with live server stats |
| [The small stuff](#the-small-stuff) | Windows habits | Force Quit, V-Cache game pinning, game launcher, auto-hiding taskbar |

---

## Miku Mixer

<img src="images/hub-mixer.png" alt="Miku Mixer: input strips, virtual inputs and five output buses">

My Voicemeeter Banana setup rebuilt on **PipeWire**, with the same layout I was used to: two hardware inputs (a USB
microphone and a wireless headset mic), two virtual inputs and five buses (A1, A2, A3, B1, B2).

- **Real effects on the mics:** RNNoise noise suppression, a gate and a compressor, all running in PipeWire's own filter
  chain, so there's no extra app in the audio path.
- **A separate monitor level,** so I can hear myself without changing what Discord gets.
- **3-band EQ knobs** on the virtual inputs, drawn from zero at the top: boost turns right, cut turns left, double-click resets.
- **Every app that's playing** shows up with its real icon, its own volume and a MAIN / AUX switch. Minecraft shows as
  Minecraft, not "java".
- **Presets, Mute all / Unmute all,** and a mute guard that won't let a mic stay muted by accident.

## Miku RGB

<img src="images/hub-rgb.png" width="560" alt="Miku RGB: effects, motion sliders, reactions and a live preview of every strip">

Lighting for the RAM sticks, motherboard and fan controller strips through the **OpenRGB** SDK, with my own effects
(Aurora, Neon Shift, Miku, Neon, Solid) and a live preview of every LED.

The part I like most is that **the lights tell me things**:
- **Pump alarm:** everything flashes red if the water pump stalls.
- **Heat:** the colours warm up as the GPU gets hot, and throb when it's really hot.
- **Mic muted:** a colour cue so I know before I start talking.
- **Audio, night time and screen lock:** react to music, change for the night, go dark when I lock the PC.

## Miku Fans + the pump guard

<img src="images/hub-fans.png" width="560" alt="Miku Fans: modes, speed curves for CPU and GPU, and the last hour of temperatures">

Radiator fans and the D5 pump through **CoolerControl**. Fans follow whichever runs hotter, the CPU or the GPU.

- **Quiet / Balanced / Performance / Custom modes,** and the game curve switches on by itself when a game starts (GameMode).
- **Curves you drag:** move a point to edit, double-click to add one, right-click to remove it.
- **The last hour** of CPU and GPU temperatures, fan and pump speeds on one graph.

Behind it runs the **pump guard**, a small root service, because a custom loop doesn't forgive mistakes. If the pump
stalls or the loop overheats it goes to 100 %, sounds a siren and lights the RGB alarm. If CoolerControl dies it falls
back to the BIOS curve, and if there's no flow at the thermal limit it powers the PC off. There's a TEST ALARM button
so I can check the whole chain without risking anything.

## Miku CPU

<img src="images/cpu.png" alt="Miku CPU: overview rings, per-thread tiles grouped by CCD with the V-Cache half first, and an applications table">

A system monitor in the style of KDE's, built around this CPU. The 9950X3D has two halves (CCDs), and only one of them
has the extra 3D V-Cache that games love, so **every thread is shown grouped by CCD, V-Cache half first**. You can see
at a glance whether a game is running where it should.

- **Overview rings** for CPU, GPU, memory and swap, plus a 60-second CPU graph.
- **Per-thread tiles** with load, clock speed and a colour that shifts from cyan to amber to pink as the load climbs.
- **An applications table** like KDE System Monitor: CPU, memory, network up and down, disk read and write per program.
  Steam games show their real name and icon instead of "GameThread".
- **End or Force end** a program from a hover button or right-click. Desktop parts (KWin, Plasma, PipeWire) are refused,
  so one misclick can't take down the desktop.
- **Light on the system:** it samples once a second, and only while its tab is on screen (about 1 % of one core).

### The GPU tab

<img src="images/gpu.png" alt="Miku CPU GPU tab: load, VRAM, power and temperature rings, card details, history graphs and VRAM per program">

Everything about the RTX 5090 in one place: load, VRAM, power against the limit and temperature as rings; hotspot
temperature, clocks, video engines, throttling reason and the PCIe link it actually negotiated; 60-second graphs on
fixed scales with a hover crosshair ("12 s ago"); and **which program holds how much video memory**, with an END
button on each row. Handy when a local AI model is sitting on 20 GB of VRAM before a game.

## Miku Screen

<img src="images/screen.png" alt="Miku Screen: live preview of the case screen, layouts, brightness and the videos stored on the screen">

The 5-inch TURZX screen inside the case only had a Windows app, so this is a **driver written from scratch** (building
on the open turing-smart-screen protocol work) plus a control app.

- **The background video plays from the screen's own SD card,** so it runs at a full 60 fps with no load on the PC.
- **The PC only draws the stats layer on top,** and only sends the pixels that changed, once a second: about 1 % of one core.
- **It doesn't fall over:** a missing sensor shows "--" instead of crashing, and if the screen drops off USB it
  reconnects on its own.
- **The app shows a live preview** of exactly what's on the case screen, with the video playing behind the stats, and
  controls for brightness, layout, clock format, flip and which stored video to play.

<img src="images/case-screen-layouts.jpg" alt="The four case screen layouts: Sidebar, Cute, Vicy and Gauges">

Four layouts: my old Windows theme redrawn sharper, a cute big-number version, my dashboard's look with giant gradient
temperatures I can read from across the room, and pink gauges.

## Miku Cam

<img src="images/cam.png" alt="Miku Cam: preview, round D-pad and zoom rocker, presets, follow me and every camera setting">

Control for my AVer CAM520 Pro PTZ camera (and any UVC camera): preview, a round D-pad and zoom rocker you hold to move,
six presets, recording and snapshots, and every picture setting with friendly names.

The impressive parts are underneath:
- **FOLLOW ME:** the camera turns to keep me in the middle of the frame. It looks for my face ten times a second (YuNet,
  about 4 ms), switches to a whole-person detector when I turn away, and with **AUTO ZOOM** zooms out when I stand up
  and back in when I sit down. If it loses me, it looks the way I went and then checks the spots I usually sit in.
- **An Xbox controller drives it like a game camera:** hold View + Menu to switch into camera mode (it rumbles, and
  games stop seeing the pad), sticks pan and tilt, triggers zoom with analog speed, buttons recall presets. Movement is
  eased and sent at 30 Hz, so it's smooth instead of stepping; I measured the jitter from the video itself and got it
  from 29-pixel jumps down to a steady 3 px per frame.
- **One owner for the camera:** a small service owns it, so the app, the controller and the tracker never fight. A
  manual move always wins and pauses tracking for 3 seconds. Turning the preview off frees the camera for OBS while
  the controls keep working.

## Miku ATEM

<img src="images/atem.png" alt="Miku ATEM: program and preview buses, transitions, downstream key and fade to black">

Blackmagic's ATEM Software Control is Windows and Mac only, and I use almost every feature of my ATEM Mini Pro, so this
is a **full control panel for Linux**: switcher, keyers, Fairlight audio, media pool, streaming and recording, macros
and settings, in seven tabs. It also has a command line (`cut`, `auto`, `ftb`, `program 3`, `macro 2`, `stream start`)
that my Stream Deck keys use.

- It finds the Mini over its USB network link by itself; no drivers or root needed.
- Every change from the hardware buttons shows up in the app within 30 ms, and it reconnects on its own.
- The streaming key is only ever shown masked.
- Six of the tabs were each built by their own Claude agent against an offline copy of the switcher's state, so none
  of them could touch the live video while it was being written.

## Miku Deck

<img src="images/deck.png" width="560" alt="Miku Deck: the Stream Deck Mini shown live, with pages, keys and brightness">

My Stream Deck Mini runs StreamController, with my own plugin (**MikuDeck**) and this editor app.

- **The deck, live:** the window shows the keys exactly as they look, gauges included.
- **Edit everything:** pages (add, rename, duplicate, delete with a backup), each key's icon, label and action (open an
  app, run a command, open a site, change page), and a **Press key** button to test it.
- **The plugin** adds live CPU and GPU heat gauges, a mic key that shows the real mute state, a clock, and
  **hold-to-run** keys for Shutdown and Reboot to Windows so a stray tap can't turn the PC off.

<img src="images/stream-deck-icons.png" width="560" alt="The Stream Deck icon set">

Every icon is rendered from one HTML template, so they all match.

## Miku Mouse & Keyboard

<img src="images/mouse.png" alt="Miku Mouse: profiles, DPI stages, report rate, lights and a top view of the mouse with a dot per button">

G Hub has no Linux version, so this does its job for my G502 HERO, G600 (and any mouse libratbag supports) and my
keyboard: onboard profiles, DPI stages, report rate, lights, and **button remaps** to another button, a special action,
a key or a key combo. Each mouse is drawn in its real shape with a numbered dot on every button; click a dot to edit it.

It's careful with the hardware: reads run in the background so a busy driver can't freeze the window, and it tells
the RGB service to leave the mice alone while it's saving to them.

## Miku Phone

<img src="images/phone.png" alt="Miku Phone with demo data: call controls, keypad, microphone choice and recent calls">

The PC as a Bluetooth headset for my phone: answer, decline and dial, a keypad, contacts and recent calls copied from
the phone, a pop-up for incoming calls, and buttons to take the call on the desk microphone or the headset (routed
through Miku Mixer). It also sends files and the clipboard to the phone. It uses PipeWire's own hands-free support, no
extra phone stack. *(Screenshot shows demo data.)*

## Miku VPN

<img src="images/vpn.png" width="320" alt="Miku VPN: connected status, live speed, ping, users and load on the server">

One big power button, and a plain answer: **PROTECTED** or **NOT PROTECTED**. Live tiles show download and upload
speed, data this session, ping, and the server's users, load and bandwidth. **FASTEST IN US** jumps to the least busy
server in one click; **CHANGE SERVER** opens a searchable list of every server, least busy first.

It drives the WireGuard profile already in NetworkManager and only rewrites the server address when switching, so it
**never reads or passes around a private key**. Mullvad works too, through its official CLI.

## The small stuff

- **Force Quit:** right-click any window's title bar (or Ctrl+Alt+End) for a Force Quit, like End task on Windows. It
  refuses to kill parts of the desktop.
- **V-Cache pinning:** a small watcher that moves every game (Steam, Proton, Wine, Minecraft) onto the V-Cache half of
  the CPU, which is what Windows' Game Bar does. No launch options needed.
- **miku-game:** one Steam launch option that turns on GameMode, MangoHud and Proton's Wayland HDR, starts trainers after
  the game, unloads my local AI models so the game gets the whole GPU, and asks "End it?" if a game hangs at start.
- **PeekDesk and Lock & Go Dark:** the taskbar stays hidden until I need it; one key locks the PC and fades the screens to
  black (OLED-friendly).
- **Reboot to Windows:** boots Windows once, then comes back to CachyOS by default.
- **MangoHud and fastfetch themes** in the same colours, so even the game overlay and the terminal match.

---

## How it was built

- **Me:** what each app does, how it looks, how it should behave when something goes wrong, and the safety rules
  (nothing destructive by accident, desktop processes protected, secrets never shown).
- **Claude Code:** the code, the tests and the fixes, plus separate review agents that read each change looking for bugs
  before I ran it. Bigger features were split into small jobs handled by parallel agents (the ATEM tabs, for example).
- **Shared base:** one small UI library gives every app the same header, cards, colours and themes, plus a crash guard.
- **Tested without a screen:** every app can render itself straight to a PNG, which is how these screenshots were made
  and how changes were checked before they reached the desktop.
- **Stack:** Python and PyQt6 on KDE Plasma (Wayland), PipeWire, OpenRGB, CoolerControl, libratbag, NetworkManager,
  BlueZ, V4L2, OpenCV, StreamController, systemd user services, KWin scripts.

<p align="center"><sub>Not affiliated with Crypton Future Media, ASUS, Blackmagic Design, AVer, Elgato, Logitech, AirVPN or Mullvad.
Hatsune Miku is © Crypton Future Media. The case screen's background art and videos aren't mine.</sub></p>
