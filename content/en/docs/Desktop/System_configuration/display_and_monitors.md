---
title: "Display and Monitor Configuration"
linkTitle: "Display and Monitors"
weight: 8
description: >-
     Configure display resolution, refresh rates, scaling and multiple monitors
     in MocaccinoOS.
---

MocaccinoOS uses the graphics stack and display configuration tools provided
by the installed desktop environment. KDE Plasma, XFCE, GNOME, MATE and COSMIC
provide graphical display settings for configuring connected monitors.

In most cases, monitors are detected automatically and can be configured
through the desktop's graphical settings.

This page explains how to configure displays, work with multiple monitors and
troubleshoot common display problems.

## Configure Displays Using the Desktop Environment

The recommended way to configure displays is through the settings application
provided by your desktop environment.

### KDE Plasma

Open **System Settings** and navigate to **Display & Monitor**.

From here you can configure:

- Screen resolution
- Refresh rate
- Display orientation
- Monitor position
- Primary display
- Display scaling

Changes can normally be applied immediately. Check that the resulting
configuration works before confirming it.

### COSMIC

Open **Settings** from the COSMIC desktop.

Select **Displays** to configure connected monitors. Depending on the COSMIC
version, you can configure:

- Screen resolution
- Refresh rate
- Display scaling
- Display orientation
- Monitor arrangement
- Primary display

COSMIC uses Wayland, so use its built-in display settings rather than
`xrandr` to configure monitors.

### XFCE

Open **Settings Manager** and select **Display**.

The display configuration tool allows you to select the resolution, refresh
rate, orientation and position of connected monitors.

### GNOME

Open **Settings** and select **Displays**.

You can configure resolution, refresh rate, orientation, scaling and the
arrangement of connected monitors.

### MATE

Open **Control Center** and select **Displays**.

The display configuration tool provides options for resolution, refresh rate,
orientation and monitor arrangement.

## Identify Connected Displays

On X11 sessions, the `xrandr` utility can be used to inspect connected
displays and their available modes.

Run:

```bash
$ xrandr
````

The output lists detected display connections, their connection status and\
supported resolutions.

For example:

```shell
Screen 0: minimum 320 x 200, current 1920 x 1080, maximum 8192 x 8192
DP-1 connected primary 1920x1080+0+0
   1920x1080     60.00*+
   1680x1050     59.95
   1280x720      60.00
HDMI-1 disconnected
```

In this example:

- `DP-1` is the connected display.
- `HDMI-1` is an available but disconnected output.
- `1920x1080` is the current resolution.
- `*` identifies the active mode.
- `+` identifies the preferred mode.

Display output names depend on the graphics hardware and driver. Your system\
may use names such as `DP-1`, `HDMI-1`, `eDP-1` or `DVI-1`.

> **Note:** `xrandr` is intended for X11 sessions. It does not provide a\
> general way to configure displays in Wayland sessions. Use the desktop\
> environment's display settings when running Wayland.

## **Configure Resolution and Refresh Rate**

On an X11 session, `xrandr` can change the active display mode.

First, identify the output name and supported modes:

```bash
$ xrandr
```

Set a resolution:

```bash
$ xrandr --output DP-1 --mode 1920x1080
```

Set a refresh rate:

```bash
$ xrandr --output DP-1 --mode 1920x1080 --rate 60
```

Replace `DP-1`, the resolution and the refresh rate with values supported by\
your display.

Changes made with `xrandr` are normally temporary and may be overwritten when\
the desktop session restarts or the display configuration is changed.

## **Configure Multiple Monitors**

Most desktop environments support multiple monitors through their graphical\
display settings.

You can usually:

- Extend the desktop across multiple monitors.
- Duplicate or mirror the primary display.
- Change the position of each monitor.
- Select which monitor is the primary display.
- Disable individual displays.

On X11, `xrandr` can also be used to arrange displays.

For example, place an external monitor to the right of the primary display:

```bash
$ xrandr --output HDMI-1 --auto --right-of DP-1
```

Place it to the left:

```bash
$ xrandr --output HDMI-1 --auto --left-of DP-1
```

Set a display as the primary output:

```bash
$ xrandr --output DP-1 --primary
```

Disable a display:

```bash
$ xrandr --output HDMI-1 --off
```

Enable a connected display using its preferred mode:

```bash
$ xrandr --output HDMI-1 --auto
```

These examples assume an X11 session. For Wayland, use the display\
configuration interface provided by the desktop environment.

## **Display Scaling**

Display scaling changes the size of interface elements relative to the\
physical screen resolution.

This is particularly useful for high-resolution displays, including 4K\
monitors and laptop screens with high pixel density.

Scaling is configured through the desktop environment:

- **KDE Plasma:** System Settings → Display & Monitor
- **GNOME:** Settings → Displays
- **XFCE:** Settings Manager → Display
- **MATE:** Control Center → Displays

Available scaling options depend on the desktop environment, display server\
and graphics hardware.

Some applications may not scale correctly when using fractional scaling or\
when mixing monitors with different scaling factors.

## **Troubleshooting**

### **Incorrect Resolution**

If the available resolution is lower than expected:

1. Check that the monitor is connected correctly.
2. Verify that the correct graphics driver is loaded.
3. Check the available modes in the desktop display settings.
4. On X11, inspect the output of `xrandr`.

The monitor's EDID information is normally used by the graphics stack to\
identify supported resolutions and refresh rates.

Faulty cables, adapters or monitor firmware can sometimes prevent the\
correct display capabilities from being detected.

### **Monitor Not Detected**

If a connected monitor is not detected:

1. Check the cable and connection.
2. Try another port or cable if available.
3. Check whether the monitor is powered on and using the correct input.
4. Restart the desktop session.
5. Check the graphics driver and system logs for errors.

### **Display Problems After a Driver Update**

If display output stops working or behaves unexpectedly after a graphics\
driver update, verify that the correct driver is installed and loaded.

You can inspect kernel messages with:

```bash
$ sudo journalctl -k -b
```

To look for graphics-related messages:

```bash
$ sudo journalctl -k -b | grep -iE 'drm|gpu|display'
```

The output may help identify driver initialization failures, connector\
detection problems or other graphics-related errors.

## **Further Reading**

- [Gentoo Wiki: Xorg Guide](https://wiki.gentoo.org/wiki/Xorg/Guide)
- [Gentoo Wiki: Xrandr](https://wiki.gentoo.org/wiki/Xrandr)
- [KDE System Settings Documentation](https://docs.kde.org/trunk_kf6/en/systemsettings/systemsettings/general.html)
- `man xrandr`