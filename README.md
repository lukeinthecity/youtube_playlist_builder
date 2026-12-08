# 🎵 YouTube Playlist Builder desktop utility

A desktop-first automation utility that compiles and syncs YouTube playlists directly from plain-text `.txt` files. By communicating natively with the YouTube Data API v3 from your local environment, this tool completely eliminates the friction of heavy web-app interfaces and browser-bloat.

> **For AI agents:** before working on this repo, read
> [`agent-playbooks`](https://github.com/lukeinthecity/agent-playbooks)'s `INCIDENT-LOG.md` —
> a cross-session, cross-repo log of novel or alarming situations from real work across this
> account's projects. Attach the repo (`add_repo` / `register_repo_root`) if it isn't already
> in session scope.

---

## ✨ Core Mechanics & Features

* **True Idempotent Syncing:** Your text file is the single source of truth. The engine automatically adds missing tracks, skips duplicates, and cleanly prunes remote tracks that have been deleted from the local file.
* **Smart Audio Curation:** * Prioritizes official video configurations by auto-selecting **"- Topic"** channel uploads.
  * Aggressively blocks low-fidelity tracks using an internal word blacklist (`remix`, `cover`, `slowed`, `sped up`, `reaction`, etc.).
* **Dynamic Audio Filters:**
  * **User-Defined Durations:** Set precise maximum video lengths to smoothly include everything from quick 2-minute tracks to massive 30+ minute ambient soundscapes and progressive epics.
  * **Conditional Live Inclusions:** Toggle the inclusion of live performances on the fly, bypassing the standard keyword filters when you want to capture concerts or session recordings.
* **Quota Preservation Engine:** Video lookups are mapped and preserved inside a local cache file. This massively slashes expensive search quota usage (100 units per search) and makes subsequent sync executions instantaneous.
* **Dual Execution Modes:** Fully operational via a native cross-platform desktop UI window or a streamlined terminal interface.

---

## 📦 Project Structure

```text
youtube-playlist-builder/
│
├── main.py             # Core API Engine, Filter Validation & CLI Entrypoint
├── gui.py              # CustomTkinter Desktop UI with Custom Filter Controls
├── test_main.py        # Smoke tests for parsing, filtering & cache helpers
├── requirements.txt    # Python dependencies
├── .gitignore          # Excludes local credentials, caches & environments
├── LICENSE.md          # MIT Open-Source License Terms
├── README.md           # Documentation
│
├── client_secret.json  # USER PROVIDED: Google Cloud Console OAuth Key (never commit)
├── token.json          # AUTOMATIC: OAuth token — stored locally; keep private
└── cache.json          # AUTOMATIC: Persistent Track-to-Video API Mapping Cache
```

---

## 💾 Windows: Download & Run (No Python Required)

Prebuilt Windows executables are published on the [Releases page](https://github.com/lukeinthecity/youtube_playlist_builder/releases).

1. Download `YouTubePlaylistSync.exe` from the latest release.
2. Put it in **its own folder** — the app reads `client_secret.json` from, and writes `token.json` / `cache.json` to, the folder it runs from.
3. Double-click the `.exe`.
4. Get your OAuth credentials from the Google Cloud Console (see the steps below), then click **Import client_secret.json…** in the app and select the downloaded file — no manual renaming or file-copying required.

**Notes:**
* The first launch takes a few seconds — the single-file build unpacks itself before the window appears.
* Windows SmartScreen may warn that the app is from an unknown publisher (the build is not code-signed). Click **More info → Run anyway**. If you'd rather not trust a prebuilt binary, the source install below produces the identical app.
* Every release is built automatically from the tagged source by [GitHub Actions](.github/workflows/release.yml) — nothing is built by hand.

Running from source (below) works on Windows, macOS, and Linux.

---

## 🐍 Setup & Environment Initialization

### 1. Initialize Virtual Environment
Navigate to your project directory inside your terminal and establish an isolated virtual environment:

```bash
# Create the environment
python -m venv venv

# Activate on Windows (Command Prompt):
venv\Scripts\activate

# Activate on Mac / Linux:
source venv/bin/activate
```

### 2. Install Dependencies
Install the required Google API components and the CustomTkinter UI toolkit:

```bash
pip install -r requirements.txt

# Optional: Enables seamless drag-and-drop integration in the GUI layout
pip install tkinterdnd2
```

---

## 🔐 Google Cloud Configuration Gate (Linking the API to the GUI)

Because this utility is entirely open-source, you must supply your own secure credentials from the Google Cloud Console. Follow these steps to generate your keys:

1. **Create Project:** Go to [Google Cloud Console](https://console.cloud.google.com/) and create a new project.
2. **Configure Consent:** Navigate to **Google Auth Platform** (this replaced the old single "OAuth consent screen" page). If this is your first time setting it up, the page shows **Google Auth Platform not configured yet** with a **Get started** button — click it and work through the wizard: enter an **App name** and your **user support email**, choose **External** for the audience (this choice is made inside the wizard), add a **contact email**, agree to the policy, and click **Create**. The **Branding** / **Audience** / **Data Access** / **Clients** tabs exist only after that wizard has been completed. Once the platform is configured (or if it already was), go to the **Audience** tab and add your email under **Test users**, then save. If you are returning to an already-configured app, you can instead fill in the minimal required fields under **Branding** and then use the **Audience** tab the same way.
3. **Generate Keys:** Go to **Credentials > + Create Credentials > OAuth client ID**. Select **Desktop app**, create, and **Download JSON**. (Google Auth Platform's **Clients** tab is a newer, equivalent path to the same OAuth client creation flow if you land there instead.) On the **Create OAuth client ID** screen, leave the **Use this client for an AI-powered agent** checkbox unchecked for this tool. The screen also notes that it may take 5 minutes to a few hours for settings to take effect — if a fresh client fails on the first sign-in, wait and try again before changing anything.
4. **Configure YouTube API:** Click on **API Library**. Search for and enable the **YouTube Data API v3**.
5. **Link to App:** Launch the GUI and click **Import client_secret.json…**, then select the file you just downloaded — it's copied into place automatically. (Running the CLI instead? Move the downloaded file into your project folder and rename it exactly to `client_secret.json`.)

---

## 🚀 Execution Guide

### Method A: Graphical Desktop Interface (Recommended)
For a seamless, interactive configuration flow, launch the multi-threaded desktop GUI dashboard:

```bash
python gui.py
```

* **Modern Interface:** A card-based layout built on [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) with rounded controls and clean typography.
* **One-Click Credential Import:** Click **Import client_secret.json…** to pick your downloaded OAuth key from anywhere on disk — no manual renaming or file-copying. The app detects and validates existing credentials automatically on launch.
* **Custom Filtering Controllers:** Adjust the duration stepper to shift maximum acceptable video length restrictions from 1 to 180 minutes, or toggle the "Allow live tracks" checkbox to dictate inclusion settings instantly.
* **Drag-and-Drop Staging:** Drag any playlist `.txt` file from your computer and drop it directly onto the entry field to instantly queue it up for processing.
* **System-Aware Themes:** Follows your OS Dark/Light mode automatically, with an in-app System / Light / Dark switcher.

### Method B: CLI Sync Engine (For Technical Users)
The command-line interface treats your local `.txt` filename as the playlist name and updates it on the fly. Create a text file with tracks ordered line-by-line (e.g., `my_list.txt`):

```text
Artist - Track Name
Artist - Track Name
```

Run the sync using standard execution flags:

```bash
# Basic Private Sync (Default 15-minute cap, Live filtered out)
python main.py my_list.txt

# Sync with custom constraints
python main.py my_list.txt --max-duration 45 --allow-live --privacy unlisted
```

---

## 🗄️ Local Files & State Persistence

This tool separates core public logic from local runtime files. All of these files live in your working directory and are excluded from version control by `.gitignore` — **treat `client_secret.json` and `token.json` like passwords and never share or commit them.**

* **`token.json`:** Written automatically after your first login. On later runs the tool reuses it (refreshing expired access tokens automatically) so you don't have to re-authenticate every time. It is a plain-text file containing your OAuth refresh token; it is only as protected as your local filesystem permissions. Delete it to force a fresh login or to revoke this machine's access (also revoke the app under your [Google account permissions](https://myaccount.google.com/permissions)).
* **`cache.json`:** Stores track-to-video lookups to save API quota. Cached matches are re-checked against your current filters (duration, live toggle, keyword blacklist) on every run, and re-searched if they no longer qualify.

---

## ⚠️ Known Limitations

* **Search quality varies.** Matches come from the top YouTube search results for each line of your text file; ambiguous track names can match the wrong video. Check the activity log after a first sync.
* **Quota usage can be high.** Each uncached track lookup costs 100 quota units of the default 10,000/day YouTube Data API allowance, so a large first sync (roughly 90+ new tracks) can exhaust a day's quota. Subsequent runs are cheap thanks to the cache.
* **Pruning is destructive by design.** Any video in the managed playlist that doesn't correspond to a line in your text file is removed on sync. Don't point the tool at a playlist you curate by hand, and don't hand-add videos to a managed playlist.
* **The cache doesn't detect removed videos.** If a cached video is later deleted or made private on YouTube, delete `cache.json` (or the affected entry) to force a fresh search.

---

## 🛠️ Troubleshooting & Configuration Gotchas

Because this tool runs in a local sandbox mode utilizing personal Google Cloud Console keys, you might encounter a few edge-case behaviors during your first synchronization handshake. Here is how to navigate them:

### 1. 🛑 Error 403: access_denied / "Access Blocked: App Not Verified"
* **The Symptom:** When trying to log into your Google account via the browser window, Google blocks the flow and displays a security warning or an access error.
* **The Cause:** Your Google Cloud project is in **Testing** mode (which is completely fine and normal). However, Google will aggressively block any authentication attempt unless the specific login email has been manually white-listed.
* **The Fix:**
  1. Open the [Google Cloud Console](https://console.cloud.google.com/).
  2. Navigate to **Google Auth Platform** > **Audience** (this replaced the old "APIs & Services > OAuth consent screen" page).
  3. Scroll down to the **Test users** sub-section and click **Add users**.
  4. Type your exact Google/YouTube email address, click **Add**, and save.
  5. Close the hung browser window, restart the utility, and log in again.

### 2. 🔍 Missing "Test Users" Section in Google Cloud
* **The Symptom:** You are looking at the Google Auth Platform's Audience configuration, but the entire "Test Users" portal is missing from the interface.
* **The Cause:** You selected **Internal** instead of **External** for the User Type. Internal setups are locked strictly to corporate Google Workspace domains. Standard `@gmail.com` accounts will be frozen out.
* **The Fix:**
  1. On the **Google Auth Platform > Audience** tab, edit the app's user type (or click *Edit App*).
  2. Reconfigure the User Type to **External**.
  3. Advance to the **Test users** setup step, add your email address, and hit save.

### 3. 👻 Error 404: "The playlist identified with the request's playlistId cannot be found"
* **The Symptom:** The script crashes out or dumps an `HttpError 404` directly into the activity log targeting a specific playlist ID string.
* **The Cause:** This is caused by **YouTube API replication lag** or a stale **Ghost Playlist**. If you recently deleted an old playlist on YouTube that matches the name of your text file, Google's distributed database nodes might still temporarily return the dead ID. When the engine attempts to add tracks to it, the server realizes it doesn't exist and throws a 404.
* **The Fix:**
  * **Option A:** Simply rename your local `.txt` file to something fresh (e.g., from `music.txt` to `my_tracks.txt`) to force the engine to bypass the stale server cache and create a clean setup.
  * **Option B:** Close the GUI, delete the auto-generated `cache.json` from your root workspace folder to clear your local lookup maps, and re-run `python gui.py`.

### ⚠️ A Note on the "Unsafe App" Warning
When authenticating in your web browser for the first time, Google will display a screen stating *"Google hasn't verified this app."* This is completely standard behavior for open-source development files. 

To bypass it safely:
1. Click the small **Advanced** link at the bottom of the warning text block.
2. Click **Go to Playlist Builder (unsafe)**.
3. Grant the script permission to manage your playlists. Your OAuth token is then saved to `token.json` in your local working directory. The tool never transmits it anywhere, but it is an ordinary file on disk — keep it private and out of version control (the provided `.gitignore` already excludes it).

---

## 🗺️ Roadmap

Shipped:

* **Desktop UI aesthetic overhaul.** The GUI was rebuilt on CustomTkinter with a card-based layout, rounded controls, and an in-app System / Light / Dark theme switcher.
* **Standalone Windows executable.** A PyInstaller build published on the Releases page, so people can download and run the GUI without installing Python, pip, or a terminal. Users still supply their own `client_secret.json` — OAuth credentials are per-developer and can't be bundled into a shared download.

Have a request? Open an issue.

---

## 🚢 Releasing (Maintainer Notes)

The [Release workflow](.github/workflows/release.yml) builds `YouTubePlaylistSync.exe` on a Windows runner and attaches it to a GitHub Release whenever a version tag is pushed:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The workflow can also be run manually from the **Actions** tab (artifact only, no release), and it rebuilds the executable on any pull request that touches the packaging inputs as a pre-merge check.

To build locally on Windows instead:

```bash
pip install -r requirements.txt tkinterdnd2 pyinstaller
pyinstaller --noconfirm --onefile --windowed --name YouTubePlaylistSync --collect-all customtkinter --collect-all tkinterdnd2 --collect-data googleapiclient gui.py
```
