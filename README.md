# Crypterm

**English** | [Русский](README.ru.md)

A desktop terminal for scalping crypto futures on Windows.

This repository holds only the installers and update files. The source code
lives in a separate private repository.

## Download

Get the latest version on the
[Releases](https://github.com/ShelDanX/crypterm-releases/releases/latest)
page. You need the `Crypterm_<version>_x64-setup.exe` file.

You don't need to download the `.sig` and `latest.json` files: they are the
signature and the version description, and the app reads them itself when
it updates.

## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft Edge WebView2. Windows 11 already has it. If it is missing, the
  installer downloads it.

## Installation

1. Download the installer and run it.
2. Windows may show a "Windows protected your PC" window: the installer is
   not code-signed. Click "More info" → "Run anyway".
3. No administrator rights are needed: the app is installed for the current
   user in `%LOCALAPPDATA%\Crypterm`.

## Updates

The app checks for new versions on its own: at startup and every 6 hours.
When a new one is out, an "X available" button appears in the top bar.

- An update is installed only when you click, in two clicks: the app
  closes, the new version is installed and the app starts again. Your
  orders and positions on the exchange stay in place.
- "×" next to the button means "don't remind me about this version".
- In "Settings → General" you can check for updates manually and switch to
  any released version, including going back to an earlier one.

Before every installation the app copies your settings and account list to
the `backups` folder. An older version may not read the settings of a newer
one; in that case you can restore them from this copy.

## Exchanges

- Binance USDⓈ-M futures: live and demo accounts.
- MEXC futures.

## Risks

Leveraged futures trading can lose all the funds in your account. The
terminal sends orders to the exchange on your behalf. Check your settings
and start with a demo account or the minimum size.
