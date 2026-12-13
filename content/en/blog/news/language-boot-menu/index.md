---
title: "Coming soon: pick your language at boot"
date: 2026-12-13
author: "Joost Ruis"
---

We are working on a new feature for the MocaccinoOS live ISOs: choosing your language straight from the boot menu. Select it, and the live session starts in that language, so you can try the system and go through the installer without changing settings first.

![The MocaccinoOS XFCE live session and installer running in Russian](Снимок%20экрана_2026-12-13_22-32-01.png)

## Which languages?

Next to the default English entry, the menu currently offers:

- Português (Brasil)
- Español (Latinoamérica) and Español (España)
- Deutsch
- Français
- Italiano
- Japanese
- Russian
- Chinese (Simplified)

The last three are listed by their English names, because the boot menu can't reliably display their own scripts.

## How it works

On UEFI systems, pick your language from the menu. On older BIOS systems, type the language code at the `boot:` prompt, for example `pt_BR` or `ja_JP`, and press Enter.

## Still in progress

This is an upcoming feature, so details may change. Typing in Japanese or Chinese needs additional input method setup, and you may still come across some English text here and there.

Have a language you would like to see, or spotted a translation that looks off? Let us know.