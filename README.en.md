# Kaufen

[Deutsch](README.md) · **English**

[![PHP 7.4+](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)](#requirements)
[![License: AGPLv3](https://img.shields.io/badge/License-AGPLv3-blue)](#license)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/burnersen)

**[⬇️ Download the latest release](../../releases/latest)** · **[🌐 Website](https://tech.burnersen.de/en/tools/kaufen-en/)** · **[☕ Buy me a coffee](https://ko-fi.com/burnersen)**

<sub>🇩🇪 Auf Deutsch: [tech.burnersen.de/tools/kaufen](https://tech.burnersen.de/tools/kaufen/)</sub>

Shared shopping lists you host yourself. The server side is PHP and SQLite, the browser side plain JavaScript and CSS. No frameworks, no dependencies, no build step, no MySQL. Runs on basic web hosting and is installed with a single file.

*Kaufen* is German for "to buy". You tap products from a ready-made catalog, sorted by category. In the store you tap them again and they stay where they are, checked off and struck through, for everyone who shares the list. What you buy regularly is suggested again in time, or put on the list by itself if you like.

Upload `kaufen-install.php`, open it in the browser, create the first account. That is the whole installation.

If you do not want anything on a server at all, tap **“Use without an account, on this device only”** on the sign-in page. All lists then stay on your own phone or computer, see [Local mode](MANUAL.md#on-this-device-only-local-mode).

<p align="center">
  <img src="docs/en/list.png" alt="The shopping list as tiles with a gradient, a symbol and counter per category, quantities, notes and “Due again soon” below" width="320">
</p>

> 💜 Like Kaufen? A ⭐ on GitHub is the easiest way to let me know.

## Requirements

- PHP 7.4 or newer (8.x recommended) with the `pdo_sqlite` extension
- A web server with PHP. **Apache** (and LiteSpeed) lock the internal folders by themselves via `.htaccess`, as long as the host honors `.htaccess` files, which almost every host does. **nginx** and other servers need two lines in their configuration, see [Protecting your data](MANUAL.md#protecting-your-data).
- **HTTPS.** Without HTTPS the password travels in plain text, and the app cannot be installed on a phone.
- For notifications on your phone in addition: the `openssl` extension, plus `curl` or `allow_url_fopen`, and the web host must allow outgoing connections. If any of that is missing, Kaufen works as usual, just without notifications. The same goes for one-tap updates.

## Installation

1. Download `kaufen-install.php` from the [latest release](../../releases/latest) and copy it to a directory on your web server.
2. PHP must be allowed to write to that directory (it creates `index.php`, the folder `app/` and later `data/` there).
3. Open `kaufen-install.php` in the browser **right away** and click "Install now". The file unpacks the program, deletes itself and redirects. Create the first account there. This account is the administrator. If the installer says it could not delete itself, please delete the file by hand.
4. **Check that the internal folders are locked from the outside** (important, see [Protecting your data](MANUAL.md#protecting-your-data)): open `https://your-address/data/config.php` and `https://your-address/app/routes/api.php`. Both must show "403 Forbidden" (or "404 Not Found"). A blank white page means the lock is not working.
5. In the menu under *Accounts* create the other accounts and invite them to the shared list in the same step.

> ⚠️ Whoever opens a freshly uploaded Kaufen that has not been set up yet becomes the administrator. So do step 3 immediately after uploading.

**Rather do it by hand?** The release also contains `kaufen-<version>.zip`. Unpack it and upload the contents of the folder `kaufen/`, that is `index.php` **and** the folder `app/`. Then open it in the browser and continue with step 4.

### On your phone

Open the address in the browser, sign in (or “Use without an account”), then choose "Add to Home screen" in the browser menu (iPhone: Share → "Add to Home Screen"). From then on Kaufen starts like an app. On a computer, Chrome and Edge offer “Install” in the address bar.

## Updating

**From version 1.10.0 the easiest way:** in the menu, *Backup and update*, tap “Check for updates now” and then “Update now”. PHP must be allowed to overwrite the program files and to open outgoing connections (curl or `allow_url_fopen`). To switch it off, set `'update_url' => ''` in `data/config.php`.

By hand: upload the new `kaufen-install.php` and open it. Only the program files are replaced, the folder `data/` is left untouched.

A backup before an update never hurts, see [Backup and restore](MANUAL.md#backup-and-restore).

## 📖 More

**[Full guide](MANUAL.md):** all pictures, how it works with every gesture, all features (shopping together, local mode, demo mode), [protecting your data](MANUAL.md#protecting-your-data) on nginx, backup and restore, structure and good to know.

## ☕ Support and disclaimer

If Kaufen saves you time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/burnersen). ☕

Kaufen is free hobby software provided as is, without any warranty, at your own risk. Make a backup regularly and before every update; if you run your own server, you are responsible for it. See sections 15 and 16 of the [license](LICENSE).

## License

GNU Affero General Public License v3.0, see [LICENSE](LICENSE).
