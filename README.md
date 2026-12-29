<p align="center">
  <img src="assets/icon.png" width="96" alt="NudgeReplay icon">
</p>

<h1 align="center">NudgeReplay</h1>
<p align="center"><b>Your MSN webcam recordings, back to life</b><br>
<code>.ml20</code> · <code>.vc</code> · <code>.udp</code> → MP4</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NSND1H7BHTX?cid=github"><img src="https://img.shields.io/badge/Microsoft%20Store-Get%20the%20app-0078d4?style=for-the-badge" alt="Get NudgeReplay from the Microsoft Store"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/zafirho/NudgeReplay?label=download&style=for-the-badge&color=0078d4" alt="Download"></a>
  <a href="https://ko-fi.com/zafirho"><img src="https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-ff5e5b?logo=ko-fi&logoColor=white&style=for-the-badge" alt="Support me on Ko-fi"></a>
</p>

<p align="center"><img src="docs/screenshot.png" alt="NudgeReplay screenshot" width="900"><br>
<img src="docs/screenshot-repair.png" alt="Repair video tab" width="900"><br>
<sub>Thumbnails in the screenshots are illustrations, not real recordings.</sub></p>

Back in the MSN Messenger days (2005–2012) many of us recorded webcam chats with
**MSN Webcam Recorder**. Those files — `.ml20`, `.udp` and `.vc` — can't be opened by
any modern player. **NudgeReplay** turns them into ordinary MP4 videos you can watch,
keep and share.

> ### 💙 Why NudgeReplay exists
> Hidden in those old files are faces and voices we may never see or hear again:
> friends who have grown older, people who moved far away, and some who are simply
> no longer with us. NudgeReplay was born to let us see them once more.
> It is a project that comes from the heart — developed with the help of Claude,
> and with a lot of passion.

## Features

- Converts **.ml20** and **.udp** (Mimic codec) and **.vc** (WMV3 video + Siren audio, with sound)
- Recovers what it can from damaged recordings: skips lost packets, orphaned frames and
  corrupted chunks instead of stopping halfway
- **Frozen-frame repair**: finds frames stuck on an earlier picture (a common defect of
  webcam recordings of that era) and rebuilds them from the frames around them with optical flow.
  Use it while converting, or on any other video (MP4, AVI, MKV, MOV, WMV, …) in the
  **Repair video** tab; the original audio is kept. It is optional and can mistake a normal
  frame for a frozen one, so compare the result with the original
- Thumbnails and a 5-second animated preview of every recording before converting
- Batch conversion of hundreds of files, smooth even with very large lists
- Remembers your list between sessions
- English and Italian interface
- **100% offline and private**: your recordings never leave your computer

## Download

**[Get NudgeReplay from the Microsoft Store](https://apps.microsoft.com/detail/9NSND1H7BHTX?cid=github)** (Windows 10 and 11, 64-bit): free,
installed and updated by the Store.

**Prefer a portable version?** Get the latest `NudgeReplay-…-windows-x64.zip` from the
[**Releases**](../../releases) page, unzip it anywhere and run `NudgeReplay.exe`.
No installation needed.

> **"Windows protected your PC"?** The zip version is not code-signed yet, so Windows SmartScreen
> may warn you the first time. Click **More info → Run anyway**.

## How to use

1. Click **Add files** or **Add folder**, or drag your recordings onto the window.
2. Click a card to see details and a preview. As in File Explorer, you can move between
   cards with the arrow keys, Home/End and Page Up/Down, or type the first letters of a name
   to jump to it; Space ticks the card, Enter opens the converted MP4.
   The **search box** (Ctrl+F) shows only the files whose name contains what you type;
   wildcards work as in File Explorer (`claudio*.vc`, `2009-0?-*`).
3. Click **Convert all** (or tick some cards and use **Convert selected**).
   The MP4 files are saved next to the originals, or in the folder you choose under **Output**.
4. Frozen frames: tick **Repair frozen frames** to fix them during conversion, or click
   **Check frozen frames** in the details panel to see how many a recording has first.
   For videos that are already MP4/AVI/…, open the **Repair video** tab: choose the video,
   **Analyze**, look at the frozen pictures found, then **Repair and save**.

## Is it safe?

NudgeReplay works 100% offline and never sends your recordings anywhere
([privacy policy](PRIVACY.md)).
Every release is scanned on VirusTotal:

| File | SHA-256 | Scan |
|---|---|---|
| `NudgeReplay-1.0.0-windows-x64.zip` | `4da0599d17f17be7e6468aa9b668f289aef34b765a1905ccd8b930218ba2497d` | [VirusTotal report](https://www.virustotal.com/gui/file/4da0599d17f17be7e6468aa9b668f289aef34b765a1905ccd8b930218ba2497d) — 0 detections (Dec 2026) |

The zip version is not code-signed yet, so Windows SmartScreen may warn you the first time:
click **More info → Run anyway**.

## Support the project

NudgeReplay is free and always will be. If it brought some memories back to life, you can
buy me a coffee on **[ko-fi.com/zafirho](https://ko-fi.com/zafirho)** — every little bit
keeps the project going (there is also a ☕ **Support** button inside the app). ⭐ Starring the repository also
helps others find it.

[![Support me on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-ff5e5b?logo=ko-fi&logoColor=white&style=for-the-badge)](https://ko-fi.com/zafirho)

## License and credits

NudgeReplay is **freeware**: free to download, use and share unmodified (see [LICENSE](LICENSE)).
It ships [FFmpeg](https://ffmpeg.org) (GPL build with x264) as a separate program; its source
code is published with every release — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
Thanks to Ramiro Polla, author of **MSN Webcam Recorder**, the program that created these files.

NudgeReplay is an independent project, not affiliated with or endorsed by Microsoft.
MSN and Messenger are trademarks of Microsoft Corporation.

---

### 🇮🇹 In italiano

> 💙 **Perché esiste NudgeReplay.** In quei vecchi file ci sono volti e voci che forse
> non rivedremmo più: amici che oggi sono cresciuti e invecchiati, persone lontane, e
> qualcuno che purtroppo non c'è più. NudgeReplay nasce per permetterci di rivederli.
> È un progetto nato dal cuore, sviluppato con l'aiuto di Claude e con tanta passione.

NudgeReplay converte in MP4 le registrazioni webcam fatte con MSN Webcam Recorder
(`.ml20`, `.udp`, `.vc`). Installala gratis dal
**[Microsoft Store](https://apps.microsoft.com/detail/9NSND1H7BHTX?cid=github)**, oppure scarica lo zip dalla pagina
**Releases**, estrailo e avvia `NudgeReplay.exe`. La lingua dell'interfaccia si cambia in alto a destra. Tutto avviene
sul tuo computer, senza connessione.

Include la **riparazione dei frame fissi** (frame bloccati su un'immagine precedente,
difetto tipico delle webcam dell'epoca): attivala durante la conversione con
**Ripara frame fissi**, oppure usa la scheda **Ripara video** per qualsiasi video
già esistente (MP4, AVI, MKV, MOV, WMV…). L'audio originale viene mantenuto. È facoltativa
e può scambiare un fotogramma normale per uno fisso: confronta il risultato con l'originale.

NudgeReplay è gratuito. Se ti ha restituito qualche ricordo, puoi offrirmi un caffè su
**[ko-fi.com/zafirho](https://ko-fi.com/zafirho)** ☕
