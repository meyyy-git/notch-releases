# Notch

An overlay theme for Trakteer, Tako, and Saweria alerts, shaped like an iPhone-style notch at the top or bottom of your OBS scene. It shows the time while things are quiet, then expands to play support alerts, TTS, mediashare videos, and requested songs with synced lyrics.

**[Download the latest Notch.exe](https://github.com/meyyy-git/notch-releases/releases/latest)**

Notch is in closed beta. You need an activation code to run it in OBS, but anyone can download it and look at the sample preview.

## What it does

- Works with Trakteer, Tako, Saweria, or any mix of them. Combined, alerts share one queue and take turns, each in its platform's color, and requested songs play in the order they came in.
- Plays ringtones, TTS, voice notes, images, GIFs, Saweria soundboard, and YouTube or TikTok mediashare inside the notch.
- Shows synced lyrics for requested songs, word by word when available. Songs in Japanese, Korean, Chinese, and other scripts show in Latin letters when a romanized version exists.
- Lets you change the accent color, the position (top or bottom), the clock format, what the notch shows when idle, and whether lyrics appear. Changes reach OBS within a couple of seconds.
- Lets you turn media share on or off for each platform, and song share for Trakteer and Tako. With media share off, donations with a video don't appear at all. With song share off, new songs aren't marked as played.
- Takes your own HTML and CSS for donation alerts and requested songs, if you want a different design.
- Remembers your overlay links, and tells you when a new version is out.
- Stays light while you stream: in the tray it uses about 12 MB of memory and no CPU.

## Get a code

Notch is in closed beta, so codes are given out by invitation. To ask for one, contact kucingbebal on [Trakteer](https://trakteer.id/kucingbebal). One code works on up to 2 PCs.

## Requirements

- Windows 10 or 11
- OBS Studio
- An internet connection to activate. After that, Notch keeps working offline for up to 21 days at a time.

## Getting started

1. Download `Notch.exe` from the [latest release](https://github.com/meyyy-git/notch-releases/releases/latest) and put it anywhere you like.
2. Open it. The Notch window opens and an icon appears in the tray next to the clock.
3. In **General**, paste your activation code and click **Activate**.
4. Pick Trakteer, Tako, Saweria, or Combined, paste your overlay link, and click **Copy link**. For Saweria, use the link of your Alert or Mediashare widget. You only paste it once: Notch remembers it.
5. In OBS, click **+**, pick **Browser**, untick **Local file**, paste the link, and set the size to 1920 × 1080.
6. Keep Notch running while you're live, and open it before OBS. To have that done for you, turn on **Start with Windows** in **General**. Closing the window doesn't stop it: click the tray icon to open it again, or right-click it and choose **Quit** to shut it down.

If the overlay is empty, Notch probably wasn't running when OBS started. Open Notch, then right-click the source in OBS and choose **Refresh**. You don't need to paste the link again.

Use only one Notch source in OBS. Two sources with the same overlay link take alerts and songs from each other, even when one of them is in a scene you're not showing.

If you use Saweria, remove its own Alert, Mediashare, and Soundboard widgets from OBS. Otherwise every donation plays twice.

Windows may show a SmartScreen warning the first time because the app isn't code-signed yet. Click **More info**, then **Run anyway**.

## Using your own design

1. Open the tab you use in OBS (Trakteer, Tako, Saweria, or Combined) and find **Custom design**.
2. Switch **Design** to **Custom**. **Donation alert** is the card for each donation. **Song** is the card when a requested song starts, and the pill while it plays. Saweria has no song requests, so its tab only shows the first one.
3. Click **Edit HTML** or **Edit CSS**. The files start as a copy of the original design, and the HTML file begins with a guide and an example you can copy.
4. Click **Open preview** and keep it next to your editor. Every save shows up there and in OBS about a second later.

Place what you need with these variables:

| Design | Variables |
| --- | --- |
| Donation alert | `{name}` `{amount}` `{price}` `{message}` `{avatar}` `{media}` `{date}` `{time}` |
| Song | `{title}` `{artist}` `{requester}` `{message}` `{amount}` `{price}` `{cover}` `{date}` `{time}` |

JavaScript, iframes, and forms are removed from designs, but you should still only use designs from people you trust.

**Reset** brings back the original design and keeps your files as `.bak` copies.

## Updating

Notch looks for a new version when it starts and when you open its window. If there is one, a pop-up shows up: click **Update now**, and Notch replaces itself and opens again. Then refresh the Notch source in OBS once. If you pick **Later**, you can still update from **General**.

Versions 1.4.0 and older can't do this yet. Quit Notch from the tray, replace `Notch.exe` with the [latest one](https://github.com/meyyy-git/notch-releases/releases/latest), and open it.

## Moving to another PC

Open Notch on the old PC, go to **General**, and click **Deactivate this PC**. Then activate with the same code on the new one. If the old PC is gone, ask kucingbebal to release it for you.

## Support

If Notch helps your streams, you can support the developer on [Trakteer](https://trakteer.id/kucingbebal).

## License and privacy

Copyright (c) 2026 kucingbebal. All rights reserved. Notch is licensed per person. The source code is not public, and the software may not be redistributed, reverse engineered, or used to train AI models. See [LICENSE](LICENSE).

[PRIVACY.md](PRIVACY.md) lists what activation sends and what stays on your PC.

Trakteer, Tako, and Saweria are trademarks of their respective owners. Notch is not affiliated with or endorsed by them.
