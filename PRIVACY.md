# Privacy

Notch runs on your own PC. This page lists what leaves it and what stays.

## Activation

When you activate, renew (about once a week), or deactivate, Notch sends these to the license server at `bridge.kucingbebal.id`:

- your activation code
- an ID for your PC. It is a one-way hash of the Windows machine ID, so the server never sees the original ID.
- your PC's name, so kucingbebal can tell your PCs apart when you ask for help
- the Notch version

The server stores the code, the hashed PC ID, the PC name, and the times of activation and last renewal. It also keeps the note kucingbebal wrote when creating your code, usually your name or email. Your IP address is used only to limit repeated attempts and is not stored by the license server. The server sits behind Cloudflare, which processes requests under its own privacy policy.

This data is used to check that a code is valid and to count how many PCs use it. It is not sold or shared. To have your activation data removed, contact kucingbebal. Removing it deactivates Notch on your PCs.

## Your overlay

Your Trakteer, Tako, and Saweria links stay on your PC: inside OBS, and in Notch's own folder so you don't have to paste them again. Notch encrypts its copy with your Windows account, so the file can't be read on another PC or by another Windows user. Notch talks to those platforms directly from your PC to show your alerts. Videos and GIFs in a donation load from the service that hosts them, such as YouTube, TikTok, or Giphy. Nothing about your alerts or supporters is sent to kucingbebal.

If you use a custom design that loads images or fonts from the web, those are requested from the addresses in the design. Your overlay link is not sent along.

## Updates

When Notch starts and when you open its window, it asks GitHub for the latest version of Notch. If you click **Update now**, it downloads the new version from GitHub. GitHub sees your IP address and the Notch version you have, as with any download. Your links, activation code, and settings are not sent.

## Lyrics

To find lyrics, Notch sends the song's title, artist, and length from your PC to public lyric services such as lrc.red, Better Lyrics, QQ Music, PaxSenix, LyricsPlus, Unison, KuGou, and LRCLIB, and to Apple's iTunes search. If you fill in the optional lrc.red email, it is sent to lrc.red and to no one else.

## Files on your PC

Notch keeps its settings, your overlay links (encrypted), your activation, any custom designs, and a short diagnostic log in `%APPDATA%\Notch`. The log hides your overlay keys. Deleting that folder removes them. Lyrics that were already found are cached in OBS's own browser storage.
