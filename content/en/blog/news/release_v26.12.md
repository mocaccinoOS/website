---
title: "MocaccinoOS v26.12"
linkTitle: "MocaccinoOS v26.12"
date: 2026-12-01
description: >-
     MocaccinoOS v26.12 release
---

Hello everybody!

We’re excited to announce the release of MocaccinoOS v26.12.

We hope you enjoy this release and the improvements it brings.

With kind regards,

Ettore Di Giacinto  
Joost Ruis  
Mihai Dobrescu  
Jerrod Frost

### Changes since 26.11

- Kernel upgraded to 6.18.65 (LTS)
- Mesa version 26.3.1
- GNU GRUB boot loader 2.16
- KDE Plasma 6.7.6
- Qt 6.11.3
- COSMIC 1.12.0
- Epic games launcher (preview) added to repository

### Issues and improvements

- Improved Out-of-the-Box NVIDIA Graphics: With NVK and Zink now enabled in Mesa, the open-source Nouveau stack delivers modern Vulkan and smoother desktop rendering right out of the box—no manual driver setup needed just to get a responsive desktop.
- Legacy NVIDIA Support on LTS: Added the nvidia-drivers-580-lts package to the repository so owners of older GTX 750, 900, and 10-series cards can still get full proprietary performance on Linux LTS kernels.
- Performance Options in the Installer: Added an optional Performance section to the Calamares Netinstaller, offering x86-64-v3 optimized libraries (AVX2) with automatic CPU fallback, and sched_ext CPU schedulers (scx_lavd and scx_bpfland) for gaming and low-latency responsiveness.
- Updated online documentation and the manual.


### Help Us Improve MocaccinoOS

You can extend your system with additional software using Flatpak, Docker, or the community repository.
We welcome your feedback — whether it's bug reports or ideas for improvement.

Explore our [documentation](https://www.mocaccino.org/docs/) to learn more.

### Project sustainability note

MocaccinoOS is currently supported by community donations totaling **approximately $1 per month**.
While development continues, this level of funding is not sufficient to sustainably support long-term work.

If you find MocaccinoOS useful and would like to help keep the project healthy, consider supporting us via donations.

https://www.mocaccino.org/docs/donate/

### Acknowledgement

MocaccinoOS builds on the incredible work of the Gentoo Linux community. We are grateful for their efforts, and all packages are compiled on our own infrastructure powered by Kairos

### Available editions

MocaccinoOS v26.12 is available in five desktop editions: KDE Plasma, XFCE, GNOME, MATE, and COSMIC.

Whether you prefer a modern, feature-rich desktop, a lightweight environment, a traditional layout, or a fresh and innovative desktop experience, there’s an edition to suit your workflow.

All editions share the same MocaccinoOS foundation, giving you a consistent approach to software management and system updates, with the freedom to choose the desktop experience that works best for you.

### Download

Check out our [download page](https://sourceforge.net/projects/mocaccino/files/) for all recent releases.