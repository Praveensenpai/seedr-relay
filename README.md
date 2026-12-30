<div align="center">

# seedr-relay

**Queue magnet links one by one: caches in Seedr, downloads locally, frees cloud space, and cleans up filenames.**

[![Download Latest](https://img.shields.io/badge/Download-Latest_Release-89b4fa?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/seedr-relay/releases/latest)
[![Quick Start](https://img.shields.io/badge/Quick_Start-Install-a6e3a1?style=for-the-badge&logo=linux&logoColor=1e1e2e)](#quick-start)
[![Usage](https://img.shields.io/badge/Usage-Commands-cba6f7?style=for-the-badge&logo=gnubash&logoColor=1e1e2e)](#usage)
[![Report Issue](https://img.shields.io/badge/Support-Issues-f38ba8?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/seedr-relay/issues)

![Release](https://img.shields.io/github/v/release/Praveensenpai/seedr-relay?style=flat-square&color=cba6f7)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-89b4fa?style=flat-square)

</div>

---

## <img src="https://api.iconify.design/lucide/monitor.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Showcase

<div align="center">
  <img src="assets/showcase.png" alt="seedr-relay showcase" width="820" />
</div>

---

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Features

| | Feature | What it does |
| :---: | :--- | :--- |
| <img src="https://api.iconify.design/lucide/list-ordered.svg?color=%2389b4fa" width="16" height="16" /> | **Persistent Queue** | Add magnets anytime from another terminal while downloads run. |
| <img src="https://api.iconify.design/lucide/send.svg?color=%23cba6f7" width="16" height="16" /> | **Phone Alerts** | Pings Telegram via `tayori` when caching and downloading finish. |
| <img src="https://api.iconify.design/lucide/hard-drive.svg?color=%23a6e3a1" width="16" height="16" /> | **Auto Space Freeing** | Clears finished items from Seedr right after downloading locally. |
| <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23f9e2af" width="16" height="16" /> | **Clean Filenames** | Strips noisy tags like `1080p`, codecs, and release groups, saving a `note.txt` log. |

---

## <img src="https://api.iconify.design/lucide/download.svg?color=%2389b4fa" width="18" height="18" align="absmiddle" /> Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/Praveensenpai/seedr-relay/main/install.sh | bash
```

Update anytime:

```bash
seedr-relay update
```

<details>
<summary>Build from source</summary>

```bash
git clone https://github.com/Praveensenpai/seedr-relay.git
cd seedr-relay && cargo build --release
install -Dm 755 target/release/seedr-relay ~/.local/bin/seedr-relay
```

</details>

---

## <img src="https://api.iconify.design/lucide/terminal.svg?color=%23a6e3a1" width="18" height="18" align="absmiddle" /> Usage

```bash
seedr-relay config --save-path ~/Downloads  # Set default download folder
seedr-relay add "magnet:?xt=urn:btih:..."   # Queue a magnet link
seedr-relay list                            # Check queued items
seedr-relay run --watch                     # Process continuously
seedr-relay clean                           # Remove finished queue entries
```

---

## License

MIT License · [Praveensenpai](https://github.com/Praveensenpai)
