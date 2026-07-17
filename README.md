<div align="center">
  <img src="assets/spotdown-banner.svg" alt="SpotiDown — your playlists, your files, your machine" width="100%">

  <br>

  [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
  [![Flask](https://img.shields.io/badge/Flask-3.x-111827?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
  [![Spotify Web API](https://img.shields.io/badge/Spotify-Web_API-1DB954?style=for-the-badge&logo=spotify&logoColor=white)](https://developer.spotify.com/documentation/web-api)
  [![Local First](https://img.shields.io/badge/Runs-100%25_Locally-22C55E?style=for-the-badge)](#privacy--security)

  **Turn a Spotify playlist into an organized local MP3 collection through a sleek, animated web interface.**

  [Quick start](#-quick-start) · [How it works](#-how-it-works) · [Troubleshooting](#-troubleshooting) · [Safety](#-responsible-use)
</div>

---

## ✨ What makes it shine

- **Beautiful browser UI** — glassmorphism, motion, live progress, playlist artwork, and a real-time activity log.
- **Simple playlist workflow** — paste a Spotify playlist URL and choose an output folder.
- **Local-first** — the Flask server and download process run on your machine.
- **Playlist-sized** — handles Spotify pagination, including playlists with more than 100 tracks.
- **Clean output** — searches each artist/title pair and converts the best available audio to 192 kbps MP3.
- **Resilient runs** — one failed track does not stop the rest of the playlist.

## 🎛 How it works

```text
Spotify playlist URL
        │
        ▼
 Spotify Web API ──► track + artist list
        │
        ▼
     yt-dlp ──► best matching audio
        │
        ▼
      FFmpeg ──► 192 kbps MP3 files
```

Spotify supplies playlist metadata only. `yt-dlp` searches for matching audio, and FFmpeg performs the MP3 conversion.

## 🚀 Quick start

### 1. Install the prerequisites

You will need:

- [Python 3.10 or newer](https://www.python.org/downloads/)
- [FFmpeg](https://ffmpeg.org/download.html) available on your `PATH`
- A free [Spotify for Developers](https://developer.spotify.com/dashboard) app

Confirm Python and FFmpeg are visible:

```bash
python --version
ffmpeg -version
```

> [!IMPORTANT]
> Install the **FFmpeg program**, not a Python package named `ffmpeg`. SpotiDown needs the `ffmpeg` and `ffprobe` executables for audio conversion.

### 2. Clone the project

```bash
git clone https://github.com/h87g254/spotdown.git
cd spotdown
```

### 3. Create a virtual environment

<details open>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

</details>

<details>
<summary><strong>macOS / Linux</strong></summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
```

</details>

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Get Spotify credentials

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Create an app and select **Web API** when Spotify asks which API you plan to use.
3. Open the app settings and copy its **Client ID** and **Client Secret**.

No redirect URI is required: SpotiDown uses Spotify's client-credentials flow to read public playlist metadata.

### 6. Launch

```bash
python app.py
```

Open **[http://localhost:5000](http://localhost:5000)**, enter your credentials and playlist URL, choose an output directory, then hit **Start Download**.

## 📁 Project layout

```text
spotdown/
├── app.py                    # Flask server, downloader, and embedded UI
├── requirements.txt          # Python dependencies
├── assets/
│   └── spotdown-banner.svg   # README artwork
├── .gitignore
└── README.md
```

Downloaded tracks go to `downloads/` by default. The folder is ignored by Git so media files are never committed accidentally.

## 🔐 Privacy & security

- The server binds to your local machine and sends playlist requests directly to Spotify.
- Credentials are entered in the browser and are never intentionally written to this repository.
- For convenience, the current UI stores the Spotify Client ID and Client Secret in your browser's `localStorage`. **Do not use it on a shared computer**, and clear site data for `localhost:5000` when finished if needed.
- Never commit a `.cache`, `.env`, Spotify secret, or downloaded media file. The included `.gitignore` covers the common cases.

## 🧰 Troubleshooting

<details>
<summary><strong>“ffmpeg not found” or audio conversion failed</strong></summary>

Install FFmpeg, restart your terminal, and confirm `ffmpeg -version` and `ffprobe -version` both work.

</details>

<details>
<summary><strong>Spotify authentication fails</strong></summary>

Copy the Client ID and Client Secret again from the same Spotify app. Make sure there are no leading/trailing spaces and that **Web API** access is selected for the app.

</details>

<details>
<summary><strong>A track downloads the wrong version</strong></summary>

SpotiDown uses the first search result for the track and artist. Live, remastered, clean, cover, or similarly named versions can occasionally be selected.

</details>

<details>
<summary><strong>A previously working download stops working</strong></summary>

Media sites change frequently. Update yt-dlp and try again:

```bash
pip install --upgrade yt-dlp
```

</details>

## ⚖ Responsible use

Only download audio you own, that is in the public domain, or that you otherwise have permission to download. You are responsible for following applicable laws and the terms of the services you use.

SpotiDown is an independent project and is not affiliated with, endorsed by, or sponsored by Spotify or YouTube. Product names and trademarks belong to their respective owners.

## 🙌 Acknowledgements

Built with [Flask](https://flask.palletsprojects.com/), [Spotipy](https://spotipy.readthedocs.io/), and [yt-dlp](https://github.com/yt-dlp/yt-dlp).

**Claude contributed to the development of this project.**

---

<div align="center">
  <sub>Made for music lovers who like beautiful tools and local control.</sub>
</div>
