---
title: "Secure File Transfer (SFTP)"
linkTitle: "SFTP"
weight: 3
description: >-
     Transfer files securely between computers using SFTP and the
     built-in OpenSSH service in MocaccinoOS.
---

SFTP (SSH File Transfer Protocol) provides secure file transfers and remote file management over an encrypted SSH connection.

Unlike traditional FTP, SFTP does not require a separate file transfer service. It uses the OpenSSH server, which is included in MocaccinoOS.

You can connect to a MocaccinoOS system from another Linux, Windows or macOS computer using command-line tools or a graphical file manager.

## How SFTP works

SFTP uses the SSH protocol for authentication, encryption and data transfer. The SSH server handles incoming connections, while the SFTP subsystem provides file transfer functionality.

The main advantages are:

- **Encryption:** Files, passwords and other data are transferred through an encrypted connection.
- **Authentication:** Supports password authentication and SSH keys.
- **No separate server:** SFTP is provided by the existing OpenSSH service.
- **Remote file management:** Browse directories, upload and download files, and manage remote files.
- **Cross-platform support:** Compatible with Linux, Windows and macOS clients.

By default, SSH and SFTP use TCP port 22.

## Enabling the SSH service

To accept incoming SFTP connections, the OpenSSH server must be running on the MocaccinoOS system.

Check its status:

```bash
$ systemctl status sshd
```

If the service is not running, start it and enable it to start automatically at boot:

```bash
$ sudo systemctl enable --now sshd
```

Once the service is running, the system can accept SSH and SFTP connections.

### Finding your IP address

To display the IP addresses assigned to your network interfaces, run:

```bash
$ ip -brief address
```

Look for the `UP` network interface and its `inet` (IPv4) or `inet6` (IPv6) address. Use the address reachable from the client computer.

You can also use the system hostname instead, provided it can be resolved by the client computer.

### Firewall configuration

If a firewall is enabled, allow incoming TCP connections on the SSH port.

The default SSH port is `22`. If you have configured SSH to use a different port, allow that port instead.

Only expose SSH to networks that require access. Avoid exposing the service directly to the public internet unless you understand and have configured the necessary security measures.

## Connecting to your MocaccinoOS system

You can connect to your system using a command-line client or a graphical file manager.

### Command line

Linux and macOS generally provide an SFTP client through OpenSSH. Windows also supports the OpenSSH client when it is installed.

Connect using:

```bash
$ sftp username@hostname
```

Replace `username` with the account name on the MocaccinoOS system and `hostname` with its hostname or IP address.

For example:

```bash
$ sftp joost@192.168.1.10
```

When connecting for the first time, SSH asks you to verify the server's host key. Check that the fingerprint belongs to the system you intend to connect to before accepting it.

You will then be prompted for the account password, unless SSH key authentication is configured.

After connecting, you enter the interactive SFTP prompt.

Some useful commands are:

| Command | Description |
|---|---|
| `pwd` | Show the current remote directory |
| `lpwd` | Show the current local directory |
| `ls` | List remote files |
| `lls` | List local files |
| `cd` | Change the remote directory |
| `lcd` | Change the local directory |
| `get file` | Download a file |
| `put file` | Upload a file |
| `mkdir directory` | Create a remote directory |
| `rm file` | Remove a remote file |
| `bye` | Close the connection |

For example, to upload a file:

```text
sftp> put document.pdf
```

To download a file:

```text
sftp> get document.pdf
```

To upload an entire directory and its contents:

```text
sftp> put -r Documents
```

### Graphical file managers

Most modern Linux file managers support SFTP directly.

Enter the following address in the location bar:

```text
sftp://username@hostname
```

For example:

```text
sftp://joost@192.168.1.10
```

You will be prompted to authenticate. Once connected, you can browse remote directories and transfer files using the normal file manager interface.

This works with file managers such as:

- **Dolphin:** KDE Plasma
- **Nautilus:** GNOME
- **Thunar:** XFCE
- **Caja:** MATE

The required SFTP integration must be available in the desktop environment.

### Windows clients

Windows supports OpenSSH SFTP through its optional OpenSSH Client feature. You can use the `sftp` command from PowerShell or Windows Terminal.

Alternatively, graphical applications provide a convenient way to manage remote files.

Popular clients include:

- [WinSCP](https://winscp.net/)
- [FileZilla](https://filezilla-project.org/)

When configuring a graphical client, select **SFTP** as the protocol and enter the hostname, username and SSH port.

## Using SSH keys instead of passwords

SSH key authentication provides a convenient and secure way to connect without entering your account password for every connection.

It uses a key pair consisting of:

- A **private key**, which stays on your client computer.
- A **public key**, which is installed on the MocaccinoOS system.

Never share your private key with other users or copy it to the remote server.

### Generating an SSH key

On the client computer, generate an Ed25519 key pair:

```bash
$ ssh-keygen -t ed25519
```

You can accept the default file location or specify another one. It is recommended to protect the private key with a passphrase.

### Installing the public key

Copy the public key to your MocaccinoOS system:

```bash
$ ssh-copy-id username@hostname
```

After installation, you should be able to connect using your SSH key:

```bash
$ sftp username@hostname
```

The private key remains on the client computer. If you configured a passphrase, you may be prompted for it.

### Disabling password authentication

For systems that only need key-based access, you can disable password authentication.

Before doing so, verify that key-based login works correctly. Keep an existing administrative session open while testing the new configuration to avoid locking yourself out.

Edit `/etc/ssh/sshd_config` and set:

```text
PasswordAuthentication no
PubkeyAuthentication yes
```

Check the configuration before restarting the service:

```bash
$ sudo sshd -t
```

If the configuration test succeeds, restart SSH:

```bash
$ sudo systemctl restart sshd
```

Make sure you can still connect using your SSH key before closing your existing session.

**Note:** These settings affect SSH access system-wide, not just SFTP. Disabling password authentication also prevents password-based SSH logins.

## Restricting accounts to SFTP access

In some situations, you may want to provide file transfer access without allowing users to obtain a regular shell on the system.

OpenSSH supports this through `internal-sftp` and the `ChrootDirectory` option.

This is an advanced configuration intended for dedicated SFTP accounts. It is not necessary for normal file transfers between trusted computers.

### Creating an SFTP group

Create a group for accounts that should be restricted to SFTP:

```bash
$ sudo groupadd sftpusers
```

Add an existing user to the group:

```bash
$ sudo usermod -aG sftpusers username
```

The user must establish a new login session for the group membership to take effect.

### Preparing the user's directory

For this example, the user's home directory is `/home/username`.

OpenSSH requires the chroot directory and its parent directories to be owned by root and not writable by the restricted user.

Set the ownership and permissions:

```bash
$ sudo chown root:root /home/username
$ sudo chmod 755 /home/username
```

Create a separate directory where the user can upload and modify files:

```bash
$ sudo mkdir /home/username/upload
$ sudo chown username:sftpusers /home/username/upload
$ sudo chmod 755 /home/username/upload
```

The user will be confined to their home directory and can write files inside the `upload` directory.

### Configuring OpenSSH

Edit `/etc/ssh/sshd_config` and add the following block at the end of the file:

```text
Match Group sftpusers
    ChrootDirectory %h
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

The configuration means:

- `Match Group sftpusers`: Applies these settings to members of the specified group.
- `ChrootDirectory %h`: Restricts the user to their home directory.
- `ForceCommand internal-sftp`: Provides SFTP access without a regular shell.
- `AllowTcpForwarding no`: Disables SSH TCP forwarding.
- `X11Forwarding no`: Disables X11 forwarding.

Check the configuration before restarting SSH:

```bash
$ sudo sshd -t
```

If the test succeeds, restart the service:

```bash
$ sudo systemctl restart sshd
```

The restricted user can now connect using an SFTP client but cannot obtain a regular SSH shell.

**Important:** Chroot restrictions require careful directory ownership and permissions. If the chroot directory is writable by the restricted user, OpenSSH will refuse the connection. Always test the configuration with a dedicated account before using it in a production environment.

## Using a non-standard SSH port

If the SSH server listens on a port other than the default port 22, specify that port when connecting.

For the command-line client, use the uppercase `-P` option:

```bash
$ sftp -P 2222 username@hostname
```

For a graphical client, enter the configured port in its connection settings.

## Troubleshooting

### Connection refused

If the client reports that the connection was refused:

1. Check that the SSH service is running.
2. Verify that you are connecting to the correct IP address or hostname.
3. Check that the server is listening on the expected port.
4. Verify that the firewall allows incoming connections.

Check the service:

```bash
$ systemctl status sshd
```

Inspect the listening sockets:

```bash
$ sudo ss -tlnp | grep sshd
```

### Permission denied

If authentication fails:

- Verify that the username and password are correct.
- Make sure the public key is installed in the correct user's `~/.ssh/authorized_keys` file.
- Check the permissions of the user's home directory and `.ssh` directory.
- Make sure the private key is available on the client.
- If using an SFTP-only account, verify its group membership and chroot permissions.

### SFTP connection fails after enabling chroot

If a restricted SFTP account cannot connect, check the ownership and permissions of the chroot directory and all its parent directories.

The chroot directory must be owned by root and must not be writable by the restricted user.

The user should have write access only to a subdirectory inside the chroot.

### Inspecting SSH logs

The SSH service writes diagnostic information to the system journal.

Inspect the current boot's SSH logs:

```bash
$ sudo journalctl -u sshd -b
```

To follow new log messages while troubleshooting:

```bash
$ sudo journalctl -u sshd -f
```

These logs can help identify authentication failures, configuration errors and connection problems.

## Further reading

- [OpenSSH](https://www.openssh.com/)
- [OpenSSH Manual Pages](https://www.openssh.com/manual.html)
- [SFTP Protocol](https://www.openssh.com/specs.html)
- [WinSCP](https://winscp.net/)
- [FileZilla](https://filezilla-project.org/)