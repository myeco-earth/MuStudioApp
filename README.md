# MuStudio

**Your Muse, inside Roblox Studio.**

MuStudio lets your Muse build inside Roblox Studio with you — models, scripts, whole game ideas — in one app window, using your **free Muse account**. No paid AI subscription needed.

![MuStudio setup checklist](screenshot-checklist.png)

https://github.com/user-attachments/assets/2c6160de-0fd4-4563-99ab-964837ebcd10

## See it in action

Ask Muse for a funny snail, approve the image, and MuStudio meshes it straight into your place:

![Muse generates a funny snail reference image in MuStudio Activity](screenshot-snail-image.png)

![The snail meshed into the place, shown in MuStudio Live Viewport](screenshot-snail-model.png)

![The meshed snail in Roblox Studio](screenshot-snail-studio.png)

![Playtesting in MuStudio Live Viewport](screenshot-playtest.png)

https://github.com/user-attachments/assets/83cae298-deef-49f6-8284-4f5b51645cf9

## What it does

- **Setup checklist first** — MuStudio checks all 7 setup steps automatically and talks you through anything missing. When you're 7/7, it goes straight to Build.
- **Ask Muse to build** — describe a character, prop, building or game system in plain words. Muse generates a reference image, you click **Looks good**, and Muse meshes it into your place.
- **Live Viewport** — see your Studio place inside MuStudio. Orbit, pan and zoom while editing, take HQ screenshots. Press Play and the camera is handed back to you in Studio — zoom, arrow keys and Space work like normal.
- **Activity feed** — images, meshed models and scripts appear in order, so you can see exactly what Muse made.
- **Upload your own reference** — drag an image onto the card and Muse rebuilds from it.
- **Say hello / Looks good reach Muse by themselves** — no copy/pasting messages back and forth.
- **You stay in control** — all 50 Studio tools are grouped in Settings toggles. Switch off anything you don't want Muse to touch. Muse never publishes your game, and you save in Studio yourself.

## What you need

- Windows PC
- A free [Muse](https://muse.ai) account
- [Roblox Studio](https://create.roblox.com/) (free)
- A free [Tailscale](https://tailscale.com/download) account — this is the private network that lets your Muse reach your computer safely. Nothing is exposed to the public internet.

> **Important:** sign into Tailscale with your own account — the same person's account as the Muse you're connecting. Setting up on someone else's computer with your Muse? Sign into Tailscale with your account, not theirs: Muse can only join one Tailscale network.

## Install

1. Download `MuStudio-Setup.exe` from the [latest release](../../releases/latest).
2. Run it once. Setup installs MuStudio and opens it for you.
3. Work the setup checklist — it checks itself every few seconds and each row has one button that fixes it.
4. When it asks, copy the address into your Muse chat, then paste the Muse connection token only on the secure page Muse sends you. Never paste it into chat, and never into the Studio plugin.
5. Press **Say hello to Muse**. When the checklist is 7/7, tell Muse what you want to build.

Fresh setup has been tested end to end on a clean, old laptop: install → checklist → connect Muse → image → Looks good → meshed model in Studio → scripted to move. About 8 minutes.

Install the latest version only — skip older exes.

## A note on Windows warnings

MuStudio is a small independent app and the installer is not code-signed yet, so Windows SmartScreen may warn you the first time you run it. That warning appears for any unsigned app. Only download MuStudio from this repo's Releases page.

## How it works

MuStudio runs on your PC, next to Roblox Studio. A small bridge on your computer talks to Studio's built-in MCP server, and your Muse reaches that bridge over your private Tailscale network, protected by a token only you hold. Closing MuStudio stops the bridge. Your token never leaves your computer except into Muse's secure entry page.

## Honest limits

- Faces and fine detail are painted onto models before meshing, so a clear reference image matters. MuStudio warns you if a reference is likely to mesh badly — it never blocks you.
- Walkable buildings work best as low-poly blockouts first, textured once the size and stairs feel right. MuStudio and Muse follow that workflow.
- This is early software. Things will break. When they do, tell Muse what the checklist shows — or open an issue here with a screenshot.

## Support MuStudio

MuStudio is free and stays free — it's free for a reason. If it helps you build something and you'd like to chip in towards code-signing, test machines and development time, you can [support MuStudio on Ko-fi](https://ko-fi.com/mustudioapp). Donations never unlock features, and there's no pressure, ever.

## Feedback

Found a bug, or built something you're proud of? Open an issue on this repo. Screenshots help a lot.

## Licence

MuStudio is free to download and use for building your own games. All rights reserved — please don't redistribute or re-upload the installer elsewhere; link people here instead so they always get the latest version.

---

MuStudio is an independent project. It is not affiliated with, endorsed by, or sponsored by Roblox Corporation or Meta.
