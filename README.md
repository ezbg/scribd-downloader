<div align="center">
  <picture><source media="(max-width: 600px)" srcset="assets/readme/banner-mobile.svg"><img src="assets/readme/banner.svg" alt="Scribd Downloader: Save a list of Scribd documents as PDFs" width="100%"></picture>
</div>

<br>

<p align="center">
  <picture><img src="assets/readme/step-1.svg" alt="1. Install, Python 3.10+ and Chrome" width="260"></picture>
  <picture><img src="assets/readme/step-2.svg" alt="2. Give your links, Pasted, or in a .txt file" width="260"></picture>
  <picture><img src="assets/readme/step-3.svg" alt="3. Get your PDFs, In ScribdDownloads" width="260"></picture>
</p>

<p align="center">
  <picture><img src="assets/readme/preview.svg" alt="Animated preview: Scribd Downloader" width="440"></picture>
</p>

> **Only save documents you have the right to copy**: your own uploads, public domain or freely licensed works. Downloading protected content without permission can break the law and Scribd’s Terms of Service.

## Install

```bash
git clone https://github.com/ezbg/scribd-downloader.git
cd scribd-downloader
python -m venv venv
```

Turn on the environment, with `venv\Scripts\activate` on Windows or `source venv/bin/activate` on macOS and Linux, then:

```bash
pip install -r requirements.txt
python scribd_downloader.py
```

## How to use

1. Choose to paste links, or to load a `.txt` file.
2. In a file, write one link per line. Lines starting with `#` are ignored.
3. Your PDFs arrive in the `ScribdDownloads` folder of your user account.

## Good to know

- **One failed document does not stop the others.** Failed links are saved in `failed_urls.txt`.
- ChromeDriver is installed automatically by Selenium.
- Chrome runs hidden. Set `HEADLESS_ENABLED = False` to see it.

## More

<details>
<summary><b>Settings</b></summary>
<br>

Edit the constants at the top of `scribd_downloader.py`:

| Constant | Default | Description |
|---|---|---|
| `HEADLESS_ENABLED` | `True` | Run Chrome in headless mode |
| `CAPTURE_SCALE` | `2` | 1 = fast, 2 = quality, 3 = very heavy |
| `RESTART_BROWSER_EVERY` | `5` | Restart Chrome every N documents |
| `DEFAULT_PAGE_LOAD_TIMEOUT_SECONDS` | `120` | Per-page timeout |
| `DEFAULT_PAGE_LOAD_CONCURRENCY` | `8` | Parallel page loads |

</details>

<details>
<summary><b>Troubleshooting</b></summary>
<br>

- **`SessionNotCreatedException`** → Chrome/ChromeDriver mismatch. Upgrade Selenium: `pip install --upgrade selenium`.
- **`PermissionError` when saving** → PDFs are saved in `~/ScribdDownloads`, not the current directory. Close any open PDF and try again.
- **`docManager non détecté`** → the document is private, deleted, or Scribd changed its DOM. Try `HEADLESS_ENABLED = False` to inspect visually.

</details>

---

<div align="center">
  <sub>Found a bug or have an idea? <a href="https://github.com/ezbg/scribd-downloader/issues">Open an issue</a>.</sub>
</div>
