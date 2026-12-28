# ClutchCall — Voice Co-Pilot for PC Games

ClutchCall is a Windows desktop voice co-pilot for PC games. Ask a question out loud and ClutchCall looks at your screen and answers in your headset, so you stop alt-tabbing to wikis and guides.

**Official download (free 10-minute trial):** https://playclutchcall.com/download

The free 10-minute trial needs no card and no API key.

## Download and install

1. Download **ClutchCall_Setup_v1.0.6_trial.exe** (68.7 MB) from https://playclutchcall.com/download
2. Optional: check the file. SHA-256: `e8b5b44ad4f6ad4a5746551dc7ef4398314f73b0329476e9ae8b5476e767423d`
3. Run the installer. Setup takes about 60 seconds.
4. Start the free 10-minute trial. No card and no API key required.

Verify on Windows (PowerShell):
```
Get-FileHash .\ClutchCall_Setup_v1.0.6_trial.exe -Algorithm SHA256
```

### Windows SmartScreen note
ClutchCall is newly released and not yet code-signed, so Windows SmartScreen may show "Windows protected your PC" with "Unknown publisher". Click **More info**, then **Run anyway**. You can compare the SHA-256 above first to confirm the file is the official build. The publisher shown after install is Blackthorn Collective.

## How ClutchCall sees your game
ClutchCall uses read-only screen capture (OBS-style) through standard Windows Desktop Duplication (dxcam). It reads the screen from outside the game, the same class of capture OBS uses. It does not inject DLLs, read game memory, draw overlays, or send macros or other input. Players are responsible for following each game's Terms of Service.

## Features
- Works with every Windows PC game, with launch profiles for Path of Exile 2, Apex Legends, ARK: Survival Ascended, League of Legends, Escape from Tarkov, and World of Warcraft
- Hands-free voice and Push-to-Talk
- Phone / second-monitor companion dashboard
- Live Google Search for current answers
- Streamer Mode for OBS, Twitch, and Kick

## Requirements
Windows 10 / 11 (64-bit), a microphone or headset, and internet.

## Trial and full license
- The free 10-minute trial needs no card and no API key.
- The full Founder's License is $15 one-time and uses Google Gemini's free API tier, so there is no ongoing AI subscription. Get it at https://playclutchcall.com or direct $15 checkout: https://whop.com/checkout/plan_0cdAL523xri1j

Releases: see the [Releases](../../releases) page. Latest: v1.0.6-trial.

Made by Blackthorn Collective.
