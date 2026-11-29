---
title: "NFS Configuration"
linkTitle: "NFS"
weight: 2
description: >-
     Configure Network File System (NFS) in MocaccinoOS to share directories
     between Linux and Unix-like systems.
---

# NFS Configuration

Network File System (NFS) allows you to share directories over a network.
It is commonly used between Linux and Unix-like systems and is particularly
useful for sharing files between computers on a trusted local network.

An NFS setup consists of two roles:

- **NFS server:** Exports local directories so other machines can access them.
- **NFS client:** Mounts directories exported by an NFS server.

This guide covers configuring both roles in MocaccinoOS.

## Requirements

NFS support requires the NFS utilities and appropriate kernel support.

The `nfs-utils` package, included in the `layers/sys-fs` layer, provides
the NFS server and client utilities. It is already installed in
MocaccinoOS, so no additional package installation is required.

The server and client must be able to communicate over the network.
For reliable access, it is recommended to use stable IP addresses or
hostnames that can be resolved consistently.

The examples below use:

- Server hostname: `mocaccino-server`
- Server IP address: `192.168.1.10`
- Client network: `192.168.1.0/24`
- Exported directory: `/srv/nfs/data`
- Client mount point: `/mnt/nfs/data`

Replace these values with the addresses and directories used in your network.

## Configure the NFS Server

### Create a Shared Directory

Create the directory you want to make available to other machines:

```bash
$ sudo mkdir -p /srv/nfs/data
````

Set its ownership and permissions according to your requirements. For\
example, to allow members of a shared group to access the directory, assign\
the appropriate group and permissions:

```bash
$ sudo chown root:users /srv/nfs/data
$ sudo chmod 2775 /srv/nfs/data
```

The example above assumes that the `users` group exists. The set-group-ID\
bit ensures that new files and directories inherit the directory's group.

Choose permissions carefully. NFS does not replace normal Linux file\
permissions.

### **Define Exported Directories**

NFS exports are configured in `/etc/exports`. Create the file if it does\
not already exist.

Each entry specifies the directory to share, the clients allowed to access\
it and the permissions granted to those clients.

For example, to grant read/write access to one client:

```shell
/srv/nfs/data 192.168.1.100(rw,sync,no_subtree_check)
```

To grant read-only access to the entire local subnet:

```shell
/srv/nfs/data 192.168.1.0/24(ro,sync,no_subtree_check)
```

You can also define multiple clients or networks in the same file.

Common export options include:

| Option             | Description                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| `rw`               | Allows clients to read and write files.                                                                    |
| `ro`               | Allows clients to read files but not modify them.                                                          |
| `sync`             | Replies only after changes have been committed to stable storage.                                          |
| `no_subtree_check` | Disables subtree checking when accessing exported directories.                                             |
| `root_squash`      | Maps remote root users to an unprivileged account. This is the default and should normally remain enabled. |

For security, restrict exports to the specific clients or networks that\
need access. Avoid using `*` unless you deliberately want to allow access\
from any client.

**Important:** NFS permissions are also affected by file ownership and\
permissions on the server. By default, NFS uses numeric user and group IDs\
to determine access. Make sure users have matching UID and GID values on\
the server and clients when appropriate.

See `man exports` for the complete list of available options.

### **Start and Enable the NFS Service**

MocaccinoOS uses systemd to manage services.

Enable and start the NFS server and its RPC binding service:

```shell
$ sudo systemctl enable --now rpcbind nfs-server
```

Check the service status:

```bash
$ systemctl status nfs-server
```

### **Apply Export Configuration**

After editing `/etc/exports`, apply the configuration:

```bash
$ sudo exportfs -arv
```

This reloads the export definitions and displays the directories being\
exported.

To inspect the active exports:

```bash
$ sudo exportfs -v
```

You can also check which directories are exported:

```bash
$ sudo showmount -e localhost
```

## **Configure an NFS Client**

An NFS client can mount directories exported by another machine.

### **Create a Mount Point**

Create a local directory where the remote share will be mounted:

```bash
$ sudo mkdir -p /mnt/nfs/data
```

Make sure the directory is not being used for other files. Files already\
present in the mount point will become hidden while the NFS share is mounted.

### **Mount an NFS Share**

Use the `mount` command to connect to the server:

```bash
$ sudo mount -t nfs mocaccino-server:/srv/nfs/data /mnt/nfs/data
```

You can use the server's IP address instead of its hostname:

```bash
$ sudo mount -t nfs 192.168.1.10:/srv/nfs/data /mnt/nfs/data
```

Verify that the share is mounted:

```bash
$ findmnt /mnt/nfs/data
```

The remote directory is now accessible through `/mnt/nfs/data`, subject to\
the permissions configured on the server.

### **Unmount an NFS Share**

To disconnect the share:

```bash
$ sudo umount /mnt/nfs/data
```

Make sure no applications are using files on the mounted share before\
unmounting it.

## **Mount NFS Shares Automatically**

To mount an NFS share automatically, add an entry to `/etc/fstab` on the\
client.

For example:

```shell
mocaccino-server:/srv/nfs/data /mnt/nfs/data nfs defaults,_netdev,nofail 0 0
```

The options used above are:

- `defaults`: Uses the default mount options.
- `_netdev`: Identifies the mount as a network filesystem.
- `nofail`: Allows the system to continue booting if the share is unavailable.

If you prefer the share to be mounted when it is first accessed, you can\
use systemd automount:

```shell
mocaccino-server:/srv/nfs/data /mnt/nfs/data nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

After editing `/etc/fstab`, reload systemd's configuration:

```bash
$ sudo systemctl daemon-reload
```

Test the configuration by mounting the entry:

```bash
$ sudo mount /mnt/nfs/data
```

For additional details, see `man fstab` and `man nfs`.

## **Firewall Configuration**

NFS traffic must be allowed through the firewall between the server and\
its clients.

For a typical NFSv4 setup, the server uses TCP port `2049`.

NFSv3 also relies on additional RPC services, including `rpcbind` and\
the mount daemon. These services may use additional ports, so firewall\
configuration is more involved.

Only allow NFS traffic from trusted clients or networks. Do not expose\
NFS services directly to the public Internet.

For more information about firewall configuration in MocaccinoOS, see\
Network Configuration.

## **Troubleshooting**

### **The Client Cannot Connect to the Server**

Check that the server is reachable:

```bash
$ ping mocaccino-server
```

Verify that the NFS server is running:

```bash
$ systemctl status nfs-server
```

Check the active exports:

```bash
$ sudo exportfs -v
```

Also verify that the firewall permits NFS traffic from the client.

### **The Export Is Not Available**

If a newly configured export does not appear, reload the export list:

```bash
$ sudo exportfs -arv
```

Check `/etc/exports` for syntax errors and make sure the exported directory\
exists.

### **Permission Denied**

NFS access depends on both the export options and the normal Linux\
permissions of the exported files and directories.

Check:

- Whether the client's IP address is allowed by `/etc/exports`.
- Whether the export is configured as `rw` or `ro`.
- Whether the user has the correct UID and GID on both systems.
- Whether the directory and its contents have suitable ownership and permissions.

Avoid using `no_root_squash` as a workaround for permission problems. It\
allows remote root users to act as root on the server's exported filesystem\
and can create a significant security risk.

### **Inspect NFS Logs**

Use the system journal to inspect NFS-related messages:

```bash
$ sudo journalctl -u nfs-server -b
```

For kernel-level messages:

```bash
$ sudo journalctl -k -b | grep -i nfs
```

## **Further Reading**

- [Gentoo Wiki: NFS](https://wiki.gentoo.org/wiki/NFS)
- [Gentoo Wiki: nfs-utils](https://wiki.gentoo.org/wiki/Nfs-utils)
- [exports(5) manual](https://man7.org/linux/man-pages/man5/exports.5.html)
- [nfs(5) manual](https://man7.org/linux/man-pages/man5/nfs.5.html)
- [systemd.mount manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html)