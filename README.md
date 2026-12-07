# Lucky Stats Live

Desktop companion for **[Lucky Stats](https://luckystats.gg)** — live stream mirroring, real-time OBS analytics overlays, automatic tournament game-data uploads, and Start.gg / Parry.gg reporting.

## Download

Grab the latest build from **[Releases](https://github.com/0xburn/lucky-stats-live-releases/releases)**:

- **Windows (10/11, x64):** `Lucky-Stats-Live-*-x64.exe`
- **macOS (Apple Silicon & Intel):** `Lucky-Stats-Live-*-universal.dmg`
- **Linux (x64):** `Lucky-Stats-Live-*-x86_64.AppImage`

## Screenshots

### Tournament Uploads
![Lucky Stats Live Uploads tab](screenshots/uploads.png)

### Stream Setup & Live Analytics
![Lucky Stats Live Stream setup tab](screenshots/stream.png)

---

## User Guide

### 1. Install

Beta builds are currently unsigned. Compare your download with the release `SHA256SUMS` file if you want to verify integrity.

- **Windows 10 or 11:** Run the `.exe` installer. If Windows SmartScreen shows *"Windows protected your PC"*, click **More info → Run anyway**.
- **macOS (11 or later):** Open the `.dmg` and drag **Lucky Stats Live** into Applications. If macOS blocks the first launch, go to **System Settings → Privacy & Security → Open Anyway**, then confirm **Open**.
- **Linux (x64):** Mark the `.AppImage` executable (`chmod +x Lucky-Stats-Live-*.AppImage`) and run it. Controller and USB drive access may require udev rules for your user.

**Automatic updates:** Starting with `0.1.0-beta.6`, installed builds check for updates automatically on startup.

---

### 2. Tournament Stream Setup

1. **Sign in:** Click **Login with Lucky Stats**. Link Start.gg in your Lucky Stats account settings, or configure your Parry.gg account in Settings.
2. **Pick your bracket:** Select your tournament, event, and singles set from the **Bracket sets** panel on the right. You can keep using your existing scoreboard software alongside Lucky Stats Live.
3. **Configure Stream setup:** Choose your saved game-data folder. For real-time win chance and positional advantage, enable **Console Relay** in your game launcher and turn on **Stream live analytics via Console Relay** (use **Find local setups** for automatic discovery, or enter a remote host and port manually).
4. **Confirm ports & Best of:** Verify Player 1 / Player 2 controller ports and Best-of before Game 1, then click **Start selected set**.
5. **Add OBS overlays:** Open **Overlays** to customize colors, sizing, and video delay, then copy the OBS browser source URL (keep overlay URLs private). Live sources follow new games automatically without changing the URL in OBS.
6. **Upload & finish:** Completed sets enter the **Uploads** tab automatically.
   - To add off-stream sets, click **Add set .zips** (multi-select `.zip` archives directly) or **Add set folder** (supports a single set folder or a parent folder of set `.zip`s / subfolders).
   - Click **Finish tournament** once all sets are uploaded to process the collection into Lucky Stats.
   - Need to add late sets after finishing? Click **Reopen uploads** on the tournament card (or directly on any blocked set row), add the remaining sets, and click **Finish tournament** again.

---

### 3. Personal Live Play

1. Open the **Live play** tab, confirm your game-data folder, and click **Start live play** before entering a game.
2. Open **Overlays → Live analytics**, choose **Live play** as the source, and add the URL as an OBS browser source on the same computer.
3. Personal games stay local and are not uploaded as tournament sets.

---

### 4. Recovery & Tips

- **Relay disconnect:** Lucky Stats Live reconnects to Console Relay automatically; if a stream setup changes mid-set, stop and resume the captured set.
- **App restart:** Account settings and queued uploads persist across restarts and retry automatically.
- **Feedback:** Report your app version, OS, and any visible error message in the Lucky Stats Discord (never share API keys or private overlay URLs).
