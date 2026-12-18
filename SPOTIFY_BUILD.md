# Gentle Shell — Spotify build

This repository carries Gentle Shell with **Spotify** and **YouTube Music**
(Ymusic) in the Music panel.

Each user configures their own free Spotify Client ID (Personal app):

1. Open <https://developer.spotify.com/dashboard>, create an app (Web API) and
   add the Redirect URI `http://127.0.0.1:8888/callback`. Copy its Client ID
   (no Client Secret is needed).
2. Install on Linux with your Client ID:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/Andrez421/gentle-shell-spotify/main/install.sh | bash -s -- --client-id YOUR_CLIENT_ID
   ```

   Or open Gentle Shell, click the music button (♪), and paste the Client ID in
   the setup screen; click **Save Client ID**.
3. Keep Spotify Premium open on this computer (or your phone), click
   **Connect Spotify** and accept in the browser.

## YouTube Music (Ymusic) — third button

Choose **Ymusic** in the Music panel, click **Open YouTube Music** and sign in
at music.youtube.com in Chrome, Chromium, Brave, Edge or Firefox. Back in the
panel click **Connect YouTube Music**: the app reads only the YouTube session
from that browser (on this click), stores it owner-only and loads your library
playlists. If no session is found it opens YouTube Music and asks you to sign
in and click Connect again; **Use manual headers** pastes copied DevTools
request headers as a fallback.

Playback is local with `mpv` + `yt-dlp` (installed in the app's music toolchain
venv on first connect) and includes play/pause, next, volume, songs list and
mood playlist search. Requirements: `mpv` on PATH and the app's music toolchain
(`uv`, installed when Music / gentle-stream is set up in Configuration → Music).

Installer, privacy notes, step-by-step guide and limits:
<https://github.com/Andrez421/gentle-shell-spotify>.

Gentle Shell is an open-source project by Gentleman Programming
(<https://gentlemanprogramming.com>).
