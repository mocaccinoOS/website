---
title: "Gaming"
linkTitle: "Gaming"
weight: 50
description: >-
     Set up gaming on MocaccinoOS with Steam, Proton, NVIDIA drivers,
     game launchers and performance monitoring tools.
---

MocaccinoOS provides a number of tools and packages to help you enjoy gaming on Linux. Steam and Proton provide access to a large library of Windows and native Linux games, while additional launchers support platforms such as Epic Games Store and GOG.

This page covers the recommended gaming setup, graphics drivers, performance tools and some common issues you may encounter.

## Graphics drivers

Having the correct graphics driver installed is essential for gaming performance and compatibility.

### AMD and Intel graphics

AMD and Intel graphics are supported through the Linux kernel and Mesa graphics stack. The required components are included in MocaccinoOS, so in most cases no additional proprietary driver installation is necessary.

For best results, keep your system and graphics stack up to date.

### NVIDIA graphics

MocaccinoOS does not install the proprietary NVIDIA drivers by default. If you use an NVIDIA graphics card and want to use the proprietary driver, you can install the appropriate package for your kernel and GPU.

For systems using the LTS kernel, the standard NVIDIA driver package is:

```bash
$ sudo luet install kernel-modules/nvidia-drivers-lts
```

#### Legacy NVIDIA support on LTS kernels

Recent NVIDIA driver releases have dropped support for several older GPU generations. To continue providing proprietary driver support for these cards, MocaccinoOS includes a dedicated legacy driver package.

The `nvidia-drivers-580-lts` package provides NVIDIA 580 drivers for:

- GeForce GTX 750 series
- GeForce GTX 900 series
- GeForce GTX 10-series

Install it with:

```bash
$ sudo luet install kernel-modules/nvidia-drivers-580-lts
```

This package is intended for systems using the MocaccinoOS LTS kernel. It replaces the regular `nvidia-drivers-lts` package, so both packages cannot be installed at the same time.

After installing or changing NVIDIA drivers, reboot your system before starting games.

You can verify that the proprietary driver is loaded with:

```bash
$ nvidia-smi
```

If the command reports your GPU and driver version, the NVIDIA driver is available.

## Steam

We recommend installing Steam directly from the MocaccinoOS desktop repository rather than using the Flatpak version. The native package integrates with the system and avoids some of the filesystem and device-access limitations that can occur with sandboxed applications.

Install Steam using:

```bash
$ sudo luet install apps/steam
```

After installation, start Steam from your application menu and sign in to your account.

### Proton

[Proton](https://github.com/ValveSoftware/Proton) is a compatibility layer developed by Valve that allows many Windows games to run on Linux. It is integrated into Steam and can be selected individually for each game.

To choose a Proton version for a game:

1. Open your Steam Library.
2. Right-click the game and select **Properties**.
3. Open **Compatibility**.
4. Under **Select compatibility tool**, choose the Proton version you want to use. Choose **Default** to go back.

Games without a native Linux version use Proton by default, so you only need this to pick another version. If a game does have a native version, selecting Proton switches it to the Windows build: Steam may download the game again and your saves may not carry over. Back them up first; see [switching between the native and Proton versions](https://steamvaults.org/blog/steam-linux-native-vs-proton-build#switch).

Not every Windows game works perfectly with Proton. Compatibility can vary depending on the game, its launcher and any anti-cheat technology it uses.

### Proton GE

[Proton GE](https://github.com/GloriousEggroll/proton-ge-custom) is a community-maintained version of Proton that includes additional patches and fixes not necessarily available in Valve's standard releases.

It can be useful for games that have issues with the standard Proton versions.

Proton GE is available in the MocaccinoOS community repository. After enabling that repository, install it with:

```bash
$ sudo luet install apps/proton-ge-custom-bin
```

Restart Steam after installation. Proton GE should then appear in the game's compatibility settings.

### GameMode

[GameMode](https://github.com/FeralInteractive/gamemode) allows games to request temporary system optimizations while they are running.

GameMode is bundled with the `apps/steam` package.

To launch a Steam game using GameMode:

1. Open your Steam Library.
2. Right-click the game and select **Properties**.
3. Enter the following in the **Launch Options** field:

```text
gamemoderun %command%
```

GameMode applies its requested optimizations while the game is running and restores the previous settings when it exits.

### VKBasalt

[VKBasalt](https://github.com/DadSchoorse/vkBasalt) is a Vulkan post-processing layer that can apply visual effects such as sharpening and color adjustments.

VKBasalt is bundled with the `apps/steam` package and can be enabled individually for games.

To enable it for a Steam game, add the following to its launch options:

```text
ENABLE_VKBASALT=1 %command%
```

You can also enable VKBasalt when launching a non-Steam game from a terminal:

```bash
$ ENABLE_VKBASALT=1 mygame
```

VKBasalt works with Vulkan applications, including games running through Proton with Vulkan-based rendering.

## Other game launchers

Steam is not the only way to play games on Linux. Several other launchers are available for accessing different game stores and libraries.

### Heroic Games Launcher

[Heroic Games Launcher](https://heroicgameslauncher.com/) supports games from the Epic Games Store, GOG and Amazon Prime Gaming.

We recommend installing Heroic through Flatpak. See the [Flatpak documentation](../software/flatpak/) for instructions on enabling and using Flatpak applications.

### Lutris

[Lutris](https://lutris.net/) is an open gaming platform that helps manage games from different sources, including standalone installers, emulators and other game launchers.

Lutris is available in the MocaccinoOS community repository. After enabling the repository, install it with:

```bash
$ sudo luet install apps/lutris
```

## Performance monitoring

### MangoHud

[MangoHud](https://github.com/flightlessmango/MangoHud) is a Vulkan and OpenGL overlay that displays performance information while a game is running.

It can show information such as:

- Frames per second (FPS)
- Frame time
- CPU and GPU utilization
- GPU temperature
- RAM and VRAM usage

MangoHud is available in the MocaccinoOS community repository. After enabling the repository, install it with:

```bash
$ sudo luet install apps/mangohud
```

To enable MangoHud for a Steam game, add the following to its launch options:

```text
mangohud %command%
```

## Using an NTFS Steam library shared with Windows

If you share a Steam library between Windows and MocaccinoOS using an NTFS partition, you may encounter problems when launching some games.

Proton creates compatibility data, including Windows prefixes, inside the Steam library. NTFS does not support all the filesystem features and filename conventions expected by Linux applications. This can lead to problems with game prefixes and files created by Proton.

The recommended approach is to keep Proton's `compatdata` directory on a Linux filesystem, even if the game files themselves are stored on NTFS.

For example, if your NTFS Steam library is mounted at `/media/gamedisk/Steam`, you can create a directory for compatibility data on your Linux filesystem:

```bash
$ mkdir -p ~/.steam/steam/steamapps/compatdata
```

If the `compatdata` directory already exists in your NTFS Steam library, make sure Steam is closed and remove or move that directory after checking that you no longer need its contents.

Then create a symbolic link from the NTFS library to the directory on your Linux filesystem:

```bash
$ ln -s ~/.steam/steam/steamapps/compatdata /media/gamedisk/Steam/steamapps/compatdata
```

Adjust the paths to match your actual Steam library location.

This keeps the game files on the shared NTFS partition while Proton stores its compatibility data on a Linux filesystem.

For the best compatibility, we recommend storing both your Steam library and Proton compatibility data on a Linux filesystem whenever possible.

## Troubleshooting

### A game does not start

Not all Windows games are fully compatible with Proton. If a game does not start:

1. Try another Proton version in the game's Compatibility settings.
2. Check whether the game has known issues with Proton.
3. Check whether the game uses anti-cheat software that is unsupported on Linux.
4. If you use Proton GE, try the standard Proton version as well.

The [ProtonDB](https://www.protondb.com/) community database is a useful resource for checking compatibility reports and suggested workarounds.

### NVIDIA driver problems

If you use an NVIDIA GPU and experience poor performance or rendering problems, first check whether the proprietary driver is loaded:

```bash
$ nvidia-smi
```

You can also inspect kernel messages related to NVIDIA:

```bash
$ sudo journalctl -k -b | grep -i nvidia
```

Make sure that the installed NVIDIA driver package matches the kernel you are running. In particular, older GTX 750, 900 and 10-series cards should use the dedicated `nvidia-drivers-580-lts` package when running the LTS kernel.

### Game performance problems

If a game performs worse than expected:

- Check that the correct graphics driver is loaded.
- Make sure the game is using the intended GPU, especially on systems with hybrid graphics.
- Check CPU and GPU utilization with MangoHud.
- Try enabling GameMode.
- Check whether the game is running with Vulkan or another supported rendering backend.

## Further reading

- [Steam](https://store.steampowered.com/)
- [Proton](https://github.com/ValveSoftware/Proton)
- [ProtonDB](https://www.protondb.com/)
- [Proton GE](https://github.com/GloriousEggroll/proton-ge-custom)
- [Heroic Games Launcher](https://heroicgameslauncher.com/)
- [Lutris](https://lutris.net/)
- [GameMode](https://github.com/FeralInteractive/gamemode)
- [VKBasalt](https://github.com/DadSchoorse/vkBasalt)
- [MangoHud](https://github.com/flightlessmango/MangoHud)
- [Using an NTFS disk with Linux and Windows](https://github.com/ValveSoftware/Proton/wiki/Using-a-NTFS-disk-with-Linux-and-Windows)