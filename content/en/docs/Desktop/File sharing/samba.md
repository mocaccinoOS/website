---
title: "Samba"
linkTitle: "Samba"
weight: 2
description: >-
     Configure Samba on MocaccinoOS to share files with Windows, macOS and
     Linux computers over a local network.
---

Samba allows a MocaccinoOS computer to share files and printers with other
devices using the Server Message Block (SMB) protocol.

This guide covers a basic standalone Samba file server on a local network.
It explains how to configure a shared directory, create Samba users, start
the service and connect to the share from another computer.

## Before You Begin

Samba is provided by the MocaccinoOS repositories. The configuration
examples in this guide assume that Samba is already installed.

You should also know:

- The directory you want to share.
- Which local users should be allowed to access it.
- The hostname or IP address of the MocaccinoOS computer.

Samba uses the Linux filesystem permissions in addition to its own
authentication. A user must have permission to access the shared directory
on the MocaccinoOS system as well as permission to connect through Samba.

## Configure Samba

Samba uses `/etc/samba/smb.conf` as its main configuration file.

MocaccinoOS provides a default configuration template. Copy it to create
the active configuration:

```bash
$ sudo cp /etc/samba/smb.conf.default /etc/samba/smb.conf
```

Open the configuration file with your preferred text editor:

```bash
$ sudo nano /etc/samba/smb.conf
```

The `[global]` section contains settings that apply to the Samba server.
For a typical home or small office network, the default workgroup
`WORKGROUP` is usually suitable.

You can change the workgroup name if your network uses a different one:

```ini
[global]
   workgroup = WORKGROUP
```

The default configuration template may contain additional example shares,
such as `[homes]` and `[printers]`. Review these sections and disable any
that you do not intend to use. In particular, avoid exposing entire home
directories when you only intend to share a specific folder.

## Create a Shared Directory

For this example, we will create a directory named `shared` under
`/srv/samba/`.

Create a dedicated group for users who should have access to the share:

```bash
$ sudo groupadd sambashare
```

Add your Linux user to the new group. Replace `username` with your
actual account name:

```bash
$ sudo usermod -aG sambashare username
```

Create the shared directory and assign ownership to the group:

```bash
$ sudo install -d -o root -g sambashare -m 2770 /srv/samba/shared
```

The permissions allow the owner and members of the `sambashare` group to
access the directory. The set-group-ID bit (`2`) ensures that newly
created files and directories inherit the `sambashare` group.

You may need to log out and back in before your new group membership
takes effect.

## Define the Samba Share

Open `/etc/samba/smb.conf` and add the following section at the end of
the file:

```ini
[Shared]
   comment = Shared files
   path = /srv/samba/shared
   browsable = yes
   read only = no
   guest ok = no
   valid users = @sambashare
   force group = sambashare
   create mask = 0660
   directory mask = 2770
```

The settings used in this example are:

| Option | Description |
|---|---|
| `comment` | A short description of the share. |
| `path` | The absolute path to the shared directory. |
| `browsable` | Makes the share visible when browsing available network shares. |
| `read only` | Set to `no` to allow authorised users to write to the share. |
| `guest ok` | Set to `no` to require authentication. |
| `valid users` | Restricts access to members of the specified group. |
| `force group` | Uses the specified group for files created through the share. |
| `create mask` | Sets the maximum permissions for newly created files. |
| `directory mask` | Sets the maximum permissions for newly created directories. |

This configuration allows members of the `sambashare` group to access
the share, provided they also have a Samba account.

**Note:** Samba permissions do not override Linux filesystem permissions.
The underlying directory and its contents must also be accessible to the
users connecting through Samba.

## Add Samba Users

Samba maintains its own password database. A Linux user account must
exist before it can be added to the Samba database.

Add a user with:

```bash
$ sudo smbpasswd -a username
```

Replace `username` with the name of the existing Linux account.

You will be prompted to enter and confirm a Samba password. This password
is used when connecting to the share from another computer.

The Samba password is separate from the user's Linux login password.
Changing one does not automatically change the other.

To disable or re-enable a Samba account:

```bash
$ sudo smbpasswd -d username
$ sudo smbpasswd -e username
```

To remove a user from the Samba password database:

```bash
$ sudo smbpasswd -x username
```

Removing a Samba account does not remove the corresponding Linux user.

## Validate the Configuration

Before starting Samba, check the configuration for syntax errors:

```bash
$ sudo testparm
```

`testparm` reads `/etc/samba/smb.conf` and reports configuration errors
and warnings. Review the output and correct any problems before continuing.

You can also display the effective configuration:

```bash
$ sudo testparm -s
```

It is good practice to run `testparm` after every significant change to
the Samba configuration.

## Start and Enable Samba

Once the configuration is ready, enable the Samba service and start it
immediately:

```bash
$ sudo systemctl enable --now smb
```

Check its status:

```bash
$ systemctl status smb
```

The `smb` service provides the SMB file-sharing functionality.

For a basic modern SMB network, this is generally sufficient. The
additional `nmb` service provides legacy NetBIOS name and browsing
functionality and is not normally required when clients can discover the
server through DNS or connect directly using its hostname or IP address.

## Access the Share

Once Samba is running, other computers on the local network can connect
to the shared directory.

### Windows

Open File Explorer and enter the following address in the location bar:

```text
\\hostname\Shared
```

Replace `hostname` with the hostname or IP address of the MocaccinoOS
computer.

For example:

```text
\\192.168.1.100\Shared
```

When prompted, enter the Samba username and password created earlier.

You can also map the share as a network drive through File Explorer.

### Linux

Most Linux desktop environments can access SMB shares directly through
their file manager.

Enter the following address in the location bar:

```text
smb://hostname/Shared
```

Alternatively, use `smbclient` from a terminal to list the available
shares:

```bash
$ smbclient -L //hostname -U username
```

To connect directly to the shared directory:

```bash
$ smbclient //hostname/Shared -U username
```

Replace `hostname` and `username` with the appropriate values.

### macOS

In Finder, select **Go → Connect to Server** and enter:

```text
smb://hostname/Shared
```

Authenticate with the Samba username and password when prompted.

## Firewall Configuration

Samba uses TCP port `445` for modern SMB file sharing.

If a firewall is enabled on MocaccinoOS, allow incoming connections to
this port from trusted devices on your local network.

Avoid exposing SMB services directly to the internet. Do not forward
port `445` from your router to the Samba server.

The older NetBIOS services use additional ports, but they are not
normally needed for a basic modern SMB setup.

For firewall configuration, see
[Network Configuration](../../network/).

## Troubleshooting

### The Samba Service Does Not Start

Check the service status:

```bash
$ systemctl status smb
```

Inspect the service logs:

```bash
$ sudo journalctl -u smb -b
```

Validate the configuration:

```bash
$ sudo testparm
```

Correct any reported configuration errors and try starting the service
again.

### The Share Is Not Accessible

Check the following:

- The `smb` service is running.
- The hostname or IP address of the server is correct.
- The firewall allows incoming SMB connections from the local network.
- The share name in the connection address matches the section name
  in `smb.conf`.
- The connecting user has a Samba account.
- The user is listed in `valid users` or belongs to the configured group.
- The Linux filesystem permissions allow access to the shared directory.

### Authentication Fails

Make sure the user exists as a Linux account and has been added to the
Samba password database:

```bash
$ sudo pdbedit -L
```

If necessary, set the Samba password again:

```bash
$ sudo smbpasswd username
```

### Permission Denied When Writing Files

Samba access permissions and Linux filesystem permissions both apply.

Check the directory ownership and permissions:

```bash
$ ls -ld /srv/samba/shared
```

Also check that the user belongs to the `sambashare` group:

```bash
$ id username
```

If the user was recently added to the group, log out and back in before
testing again.

## Further Reading

- [Samba Documentation](https://www.samba.org/samba/docs/)
- [smb.conf manual](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [Gentoo Wiki: Samba](https://wiki.gentoo.org/wiki/Samba)
- `man smb.conf`
- `man smbpasswd`
- `man testparm`