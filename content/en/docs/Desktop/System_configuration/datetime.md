---
title: "Date and Time"
linkTitle: "Date and Time"
weight: 1
description: >-
     Configure the system date, time zone and automatic time synchronization
     in MocaccinoOS using timedatectl.
---

# Date and Time Configuration

MocaccinoOS uses `systemd` to manage the system clock, date, time zone and network time synchronization.

The `timedatectl` command provides a convenient way to configure and manage these settings.

## Checking the current date and time

To display the current system time, time zone and synchronization status, run:

```bash
$ timedatectl
```

The output includes:

- Local time
- Universal Coordinated Time (UTC)
- Hardware Real-Time Clock (RTC)
- Configured time zone
- System clock synchronization status
- Network Time Protocol (NTP) status

## Configuring the time zone

To list all available time zones:

```bash
$ timedatectl list-timezones
```

You can also filter the list. For example:

```bash
$ timedatectl list-timezones | grep Europe
```

To configure the time zone, use `set-timezone`.

For example, to configure the Netherlands:

```bash
$ sudo timedatectl set-timezone Europe/Amsterdam
```

You can verify the configuration by running:

```bash
$ timedatectl
```

## Enabling automatic time synchronization (NTP)

It is recommended to enable network time synchronization so that your system clock stays accurate automatically.

To enable NTP synchronization:

```bash
$ sudo timedatectl set-ntp true
```

This enables and starts the first available network time synchronization service.

To check the synchronization status:

```bash
$ timedatectl
```

You can also check the status of the time synchronization service:

```bash
$ timedatectl timesync-status
```

The latter command provides additional information when `systemd-timesyncd` is being used.

To disable automatic time synchronization:

```bash
$ sudo timedatectl set-ntp false
```

## Manually setting the system date and time

If you need to configure the system clock manually, first disable automatic time synchronization:

```bash
$ sudo timedatectl set-ntp false
```

You can then set the date and time using the following format:

```bash
$ sudo timedatectl set-time "2026-11-29 14:30:00"
```

The format is:

```text
YYYY-MM-DD HH:MM:SS
```

Once configured, you can verify the new date and time:

```bash
$ timedatectl
```

If you want to resume automatic synchronization afterwards:

```bash
$ sudo timedatectl set-ntp true
```

## Hardware clock (RTC)

The hardware clock, also known as the Real-Time Clock (RTC), is usually located on the motherboard. It keeps track of time even when the computer is powered off.

Linux systems generally use UTC for the hardware clock and apply the configured time zone when displaying local time.

This is the recommended configuration and is also the default for most Linux installations.

To check the hardware clock configuration:

```bash
$ timedatectl
```

Look for the `RTC in local TZ` entry. Ideally, it should report:

```text
RTC in local TZ: no
```

To configure the hardware clock to use UTC:

```bash
$ sudo timedatectl set-local-rtc 0
```

Using UTC avoids problems with time zone changes and daylight saving time.

**Note:** Using local time for the hardware clock is generally discouraged. It may be necessary in certain dual-boot configurations, particularly when another operating system expects the hardware clock to use local time.

## Additional information

For more information about `timedatectl`, consult its manual page:

```bash
$ man timedatectl
```

You can also consult the following resources:

- [Gentoo Wiki – System time](https://wiki.gentoo.org/wiki/System_time)
- [systemd – timedatectl](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)
