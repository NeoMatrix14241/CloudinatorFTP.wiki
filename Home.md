<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌩️ CloudinatorFTP</h1>
<p>A lightweight, self-hosted web file manager that runs on <strong>Android (Termux), Linux, and Windows</strong> and exposes itself to the internet via Cloudflare Tunnels. Access your device's storage from anywhere.</p>
<p><img src="https://img.shields.io/badge/Android-Termux-3DDC84?logo=android" alt="Android">
<img src="https://img.shields.io/badge/Linux-supported-FCC624?logo=linux" alt="Linux">
<img src="https://img.shields.io/badge/Windows-supported-0078D6?logo=windows" alt="Windows"></p>
<hr>
<h2>📚 Wiki Pages</h2>
<h3>🪟 <a href="https://claude.ai/chat/Windows-Deployment-Guide">Windows Deployment Guide</a></h3>
<p>Step-by-step setup for Windows 10/11 and Windows Server. Covers Python installation, virtual environment, dependency setup, storage configuration, user management, and running the server using the Waitress WSGI production server or the Flask development server. Includes <code>.bat</code> launcher files for easy startup.</p>
<hr>
<h3>🐧 <a href="https://claude.ai/chat/Linux-Deployment-Guide">Linux Deployment Guide</a></h3>
<p>Full installation guide for Ubuntu, Debian, Fedora, CentOS, Arch, and other Linux distributions. Covers system dependencies (<code>libvips</code>, <code>ffmpeg</code>), virtual environment setup, storage path recommendations, firewall configuration, and setting up a <strong>systemd service</strong> for automatic startup on boot. Also covers exposing the server via Cloudflare Tunnel or direct firewall port.</p>
<hr>
<h3>📱 <a href="https://claude.ai/chat/Android-Deployment-Guide">Android Deployment Guide</a></h3>
<p>Deploy CloudinatorFTP directly on your Android phone using <strong>Termux</strong> (F-Droid/GitHub version — not Play Store). Covers the full Termux package installation including patches required for <code>PyPPMd</code> and <code>pthread_cancel()</code> on Android's bionic libc, storage permission setup via <code>termux-setup-storage</code>, Android storage path options, and running persistently in the background using <code>tmux</code>.</p>
<hr>
<h3>🌐 <a href="https://claude.ai/chat/APACHE-Deployment-Guide-(Windows)-%E2%80%90-Experimental">APACHE Deployment Guide (Windows) ‐ Experimental</a></h3>
<p>Production deployment on <strong>Windows using XAMPP Apache + mod_wsgi</strong> instead of the built-in Waitress server. Covers installing <code>mod_wsgi</code>, creating the <code>myflaskapp.wsgi</code> entry point, configuring Apache Virtual Hosts, enabling daemon process mode, and differences between development and production environments. Marked experimental — recommended for advanced users.</p>
<hr>
<h3>☁️ <a href="https://claude.ai/chat/Advanced-Cloudflare-Tunnelling-Setup">Advanced Cloudflare Tunnelling Setup</a></h3>
<p>End-to-end guide for exposing CloudinatorFTP on your <strong>own custom domain</strong> using a persistent Cloudflare Tunnel (instead of the temporary <code>trycloudflare.com</code> URL). Covers domain onboarding to Cloudflare, nameserver configuration, installing and authenticating <code>cloudflared</code>, creating and configuring a named tunnel, setting up DNS routes, and installing <code>cloudflared</code> as a <strong>Windows service</strong> for automatic startup. Includes a PowerShell quick-setup script.</p>
<hr>
<h2>✨ Features</h2>
<ul>
<li><strong>File Management</strong> — Upload, download, move, copy, rename, and delete files and folders from any browser</li>
<li><strong>Parallel Chunked Uploads</strong> — Multi-file uploads with configurable parallel workers and chunk sizes for maximum throughput</li>
<li><strong>Folder Upload</strong> — Upload entire directory trees with structure preserved</li>
<li><strong>Adaptive HLS Video Streaming</strong> — Plays any format including MKV x265/HEVC, AVI, WMV via ffmpeg transcoding. Quality ladder auto-detected from source resolution including non-standard heights (open matte, scope)</li>
<li><strong>Role-Based Access Control</strong> — <code>readwrite</code> for full access, <code>readonly</code> for browse/download only</li>
<li><strong>In-Browser File Preview</strong> — Images, video, audio, PDF, text files, Office documents, and archive contents</li>
<li><strong>Storage Dashboard</strong> — Live disk usage, free space, and file count</li>
<li><strong>Built-in Speed Test</strong> — Test your connection directly from the UI</li>
<li><strong>Cloudflare Tunnel Support</strong> — Expose your server to the internet securely with no port forwarding</li>
</ul>
<hr>
<h2>🔧 Dependencies</h2>

Tool | Purpose
-- | --
Python 3.10+ | Runtime
FFmpeg v57 | HLS video transcoding (optional)
libvips v8.18.1 | Image processing
Cloudflared | Tunnel to internet (optional)
Video.js v10 | Browser video player
PDF.js v3.11.174 | PDF preview
Font Awesome v7.2.0 | Icons


<hr>
<h2>🤝 Contributing</h2>
<p>Pull requests are welcome! Please open an issue first to discuss major changes.</p>
<ul>
<li>🐛 <a href="https://github.com/NeoMatrix14241/CloudinatorFTP/issues">Report a bug</a></li>
<li>💡 <a href="https://github.com/NeoMatrix14241/CloudinatorFTP/discussions">Request a feature</a></li>
<li>📂 <a href="https://github.com/NeoMatrix14241/CloudinatorFTP/tree/dev">Source code</a></li>
</ul>
<hr>
<h2>📄 License</h2>
<p>Apache License 2.0 — see <a href="https://github.com/NeoMatrix14241/CloudinatorFTP/blob/dev/LICENSE">LICENSE</a> for details.</p>
<hr>
<p><em>CloudinatorFTP by <a href="https://github.com/NeoMatrix14241">NeoMatrix14241</a></em></p></body></html><!--EndFragment-->
</body>
</html># 🌩️ CloudinatorFTP

A lightweight, self-hosted web file manager that runs on **Android (Termux), Linux, and Windows** and exposes itself to the internet via Cloudflare Tunnels. Access your device's storage from anywhere.

![Android](https://img.shields.io/badge/Android-Termux-3DDC84?logo=android)
![Linux](https://img.shields.io/badge/Linux-supported-FCC624?logo=linux)
![Windows](https://img.shields.io/badge/Windows-supported-0078D6?logo=windows)

---

## 📚 Wiki Pages

### 🪟 [[Windows Deployment Guide](https://claude.ai/chat/Windows-Deployment-Guide)](Windows-Deployment-Guide)
Step-by-step setup for Windows 10/11 and Windows Server. Covers Python installation, virtual environment, dependency setup, storage configuration, user management, and running the server using the Waitress WSGI production server or the Flask development server. Includes `.bat` launcher files for easy startup.

---

### 🐧 [[Linux Deployment Guide](https://claude.ai/chat/Linux-Deployment-Guide)](Linux-Deployment-Guide)
Full installation guide for Ubuntu, Debian, Fedora, CentOS, Arch, and other Linux distributions. Covers system dependencies (`libvips`, `ffmpeg`), virtual environment setup, storage path recommendations, firewall configuration, and setting up a **systemd service** for automatic startup on boot. Also covers exposing the server via Cloudflare Tunnel or direct firewall port.

---

### 📱 [[Android Deployment Guide](https://claude.ai/chat/Android-Deployment-Guide)](Android-Deployment-Guide)
Deploy CloudinatorFTP directly on your Android phone using **Termux** (F-Droid/GitHub version — not Play Store). Covers the full Termux package installation including patches required for `PyPPMd` and `pthread_cancel()` on Android's bionic libc, storage permission setup via `termux-setup-storage`, Android storage path options, and running persistently in the background using `tmux`.

---

### 🌐 [[APACHE Deployment Guide (Windows) ‐ Experimental](https://claude.ai/chat/APACHE-Deployment-Guide-(Windows)-%E2%80%90-Experimental)](APACHE-Deployment-Guide-(Windows)-‐-Experimental)
Production deployment on **Windows using XAMPP Apache + mod_wsgi** instead of the built-in Waitress server. Covers installing `mod_wsgi`, creating the `myflaskapp.wsgi` entry point, configuring Apache Virtual Hosts, enabling daemon process mode, and differences between development and production environments. Marked experimental — recommended for advanced users.

---

### ☁️ [[Advanced Cloudflare Tunnelling Setup](https://claude.ai/chat/Advanced-Cloudflare-Tunnelling-Setup)](Advanced-Cloudflare-Tunnelling-Setup)
End-to-end guide for exposing CloudinatorFTP on your **own custom domain** using a persistent Cloudflare Tunnel (instead of the temporary `trycloudflare.com` URL). Covers domain onboarding to Cloudflare, nameserver configuration, installing and authenticating `cloudflared`, creating and configuring a named tunnel, setting up DNS routes, and installing `cloudflared` as a **Windows service** for automatic startup. Includes a PowerShell quick-setup script.

---

## ✨ Features

- **File Management** — Upload, download, move, copy, rename, and delete files and folders from any browser
- **Parallel Chunked Uploads** — Multi-file uploads with configurable parallel workers and chunk sizes for maximum throughput
- **Folder Upload** — Upload entire directory trees with structure preserved
- **Adaptive HLS Video Streaming** — Plays any format including MKV x265/HEVC, AVI, WMV via ffmpeg transcoding. Quality ladder auto-detected from source resolution including non-standard heights (open matte, scope)
- **Role-Based Access Control** — `readwrite` for full access, `readonly` for browse/download only
- **In-Browser File Preview** — Images, video, audio, PDF, text files, Office documents, and archive contents
- **Storage Dashboard** — Live disk usage, free space, and file count
- **Built-in Speed Test** — Test your connection directly from the UI
- **Cloudflare Tunnel Support** — Expose your server to the internet securely with no port forwarding

---

## 🔧 Dependencies

| Tool | Purpose |
|------|---------|
| [[Python 3.10+](https://www.python.org/)](https://www.python.org/) | Runtime |
| [[FFmpeg v57](https://www.ffmpeg.org/)](https://www.ffmpeg.org/) | HLS video transcoding (optional) |
| [[libvips v8.18.1](https://www.libvips.org/)](https://www.libvips.org/) | Image processing |
| [[Cloudflared](https://github.com/cloudflare/cloudflared)](https://github.com/cloudflare/cloudflared) | Tunnel to internet (optional) |
| [[Video.js v10](https://videojs.org/)](https://videojs.org/) | Browser video player |
| [[PDF.js v3.11.174](https://mozilla.github.io/pdf.js/)](https://mozilla.github.io/pdf.js/) | PDF preview |
| [[Font Awesome v7.2.0](https://fontawesome.com/)](https://fontawesome.com/) | Icons |

---

## 🚀 Quick Start

### 1. Clone the repository

**Stable (main):**
```bash
git clone https://github.com/NeoMatrix14241/CloudinatorFTP.git
cd CloudinatorFTP
```

**Development (dev):**
```bash
git clone -b dev https://github.com/NeoMatrix14241/CloudinatorFTP.git
cd CloudinatorFTP
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure storage

```bash
python setup_storage.py
```

### 4. Set up users

Default credentials created automatically:

| Username | Password | Role |
|----------|----------|------|
| `admin` | `admin123` | readwrite |
| `guest` | `guest123` | readonly |

> 🚨 **Change these immediately before exposing to the internet!**

Manage users:
```bash
python create_user.py
```

### 5. Start the server

**Production (recommended):**
```bash
python prod_server.py
```

**Development/testing:**
```bash
python dev_server.py
```

### 6. Expose to the internet

```bash
cloudflared tunnel --url http://localhost:5000
```

You'll get a public URL like `https://random-words-12345.trycloudflare.com`. For a persistent custom domain, see the [[Advanced Cloudflare Tunnelling Setup](https://claude.ai/chat/Advanced-Cloudflare-Tunnelling-Setup)](Advanced-Cloudflare-Tunnelling-Setup) guide.

---

## ⚙️ Default Server Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Port | `5000` | Configurable via `config.py` |
| Host | `0.0.0.0` | Listens on all interfaces |
| Chunk Size | `10 MB` | For large file uploads |
| Max Upload Size | `16 GB` | `17179869184` bytes |
| Session Lifetime | `1 hour` | |
| HLS Min File Size | `25 MB` | Files below this play raw |
| HLS Forced Formats | `mkv, avi, wmv, flv, mov, mpg, mpeg, m2ts, mts, ogv, ts, 3gp` | Always transcoded regardless of size |
| Image Compression Threshold | `3 MB` | |
| WebP Quality | `50` | Lossy, 1–100 |

---

## 👥 User Roles

| Role | Permissions |
|------|-------------|
| `readwrite` | Upload, download, create folders, move, copy, rename, delete |
| `readonly` | Browse and download only |

Manage users at any time with:
```bash
python create_user.py
```

Debug login issues with:
```bash
python debug_passwords.py
```

---

## 📂 Storage Paths

### Android (Termux)

| Location | Path |
|----------|------|
| Downloads ⭐ | `/storage/emulated/0/Download/CloudflareFTP` |
| Documents | `/storage/emulated/0/Documents/CloudflareFTP` |
| Internal Root | `/storage/emulated/0/CloudflareFTP` |
| Termux only (private) | `~/uploads` |

### Linux

```
~/CloudflareFTP
~/Documents/CloudflareFTP
/srv/cloudinator/files       ← recommended for servers
```

### Windows

```
%USERPROFILE%\Documents\CloudflareFTP
%USERPROFILE%\Downloads\CloudflareFTP
%USERPROFILE%\Desktop\CloudflareFTP
```

---

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| Login fails | Run `python debug_passwords.py` |
| Database corrupted | Run `python reset_db.py` |
| Looping redirects on login | Run `python revoke_session.py` |
| Port 5000 in use | Change port in `config.py` or kill the process |
| `bcrypt` fails to install | `pkg install clang python libcrypt` (Android) or `sudo apt install build-essential python3-dev` (Linux) |
| Files not visible in Android | Ensure path starts with `/storage/emulated/0/` and `termux-setup-storage` was run |
| Cloudflare tunnel disconnects | Keep terminal open or use `tmux` (Android/Linux) / install as a Windows service |

---

## 🤝 Contributing

Pull requests are welcome! Please open an issue first to discuss major changes.

- 🐛 [[Report a bug](https://github.com/NeoMatrix14241/CloudinatorFTP/issues)](https://github.com/NeoMatrix14241/CloudinatorFTP/issues)
- 💡 [[Request a feature](https://github.com/NeoMatrix14241/CloudinatorFTP/discussions)](https://github.com/NeoMatrix14241/CloudinatorFTP/discussions)
- 📂 [[Source code](https://github.com/NeoMatrix14241/CloudinatorFTP/tree/dev)](https://github.com/NeoMatrix14241/CloudinatorFTP/tree/dev)

---

## 📄 License

Apache License 2.0 — see [[LICENSE](https://github.com/NeoMatrix14241/CloudinatorFTP/blob/dev/LICENSE)](https://github.com/NeoMatrix14241/CloudinatorFTP/blob/dev/LICENSE) for details.

---

*CloudinatorFTP by [[NeoMatrix14241](https://github.com/NeoMatrix14241)](https://github.com/NeoMatrix14241)*