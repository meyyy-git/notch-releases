# Notch

Trakteer and Tako alerts in an iPhone-style notch at the top of your OBS scene. It shows the time while things are quiet, then expands to play support alerts, TTS, mediashare videos, and requested songs with synced lyrics.

**[Download the latest Notch.exe](https://github.com/meyyy-git/notch-releases/releases/latest)**

## What it does

- Works with Trakteer, Tako, or both at once. With both, alerts share one queue and take turns, each in its platform's color, and requested songs play in the order they came in.
- Plays ringtones, TTS, voice notes, images, and YouTube or TikTok mediashare inside the notch.
- Shows synced lyrics for requested songs, word by word when available, and romaji for Japanese songs.
- Lets you change the accent color, the clock format, what the notch shows when idle, and whether lyrics appear. Changes reach OBS within a couple of seconds.
- Stays light while you stream: in the tray it uses about 12 MB of memory and no CPU.

## Requirements

- Windows 10 or 11
- OBS Studio

## Getting started

1. Download `Notch.exe` from the [latest release](https://github.com/meyyy-git/notch-releases/releases/latest) and put it anywhere you like.
2. Open it. The Notch window opens and an icon appears in the tray next to the clock.
3. Pick Trakteer, Tako, or Trakteer + Tako, paste your overlay link, and click **Copy link**.
4. In OBS, click **+**, pick **Browser**, untick **Local file**, paste the link, and set the size to 1920 × 1080.
5. Keep Notch running while you're live. Closing the window doesn't stop it: click the tray icon to open it again, or right-click it and choose **Quit** to shut it down.

Updating from 1.0? Your OBS links keep working, so you only need to replace `Notch.exe`.

Windows may show a SmartScreen warning the first time because the app isn't code-signed yet. Click **More info**, then **Run anyway**.

## Support

If Notch helps your streams, you can support the developer on [Trakteer](https://trakteer.id/kucingbebal).

## License

Copyright (c) 2026 kucingbebal. All rights reserved. Notch is free to use for your own streams, but the source code is not public and the software may not be redistributed, reverse engineered, or used to train AI models. See [LICENSE](LICENSE).

Trakteer and Tako are trademarks of their respective owners. Notch is not affiliated with or endorsed by them.
