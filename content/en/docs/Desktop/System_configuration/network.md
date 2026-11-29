---
title: "Network Configuration"
linkTitle: "Network Configuration"
weight: 7
description: >-
     Configure wired and wireless networking, static IP addresses,
     DNS and firewall settings in MocaccinoOS.
aliases:
     - /docs/desktop/network/
---

MocaccinoOS uses NetworkManager to manage network connections by default. It handles wired and wireless connections and can be controlled through the desktop environment, the `nmcli` command-line tool, or the `nmtui` text interface.

For users who prefer a more minimal network configuration, `systemd-networkd` is also available as an alternative.

## NetworkManager

NetworkManager is the recommended option for most desktop installations. It automatically manages network interfaces and connections, including Wi-Fi and Ethernet.

### Checking network status

Check the general NetworkManager status:

```bash
nmcli general status
````

List available network interfaces and their current state:

```bash
nmcli device status
```

List configured network connections:

```bash
nmcli connection show
```

To inspect a particular connection:

```bash
nmcli connection show "Wired connection 1"
```

The connection name may differ depending on your installation.

### **Wi-Fi**

List available wireless networks:

```bash
nmcli device wifi list
```

Connect to a wireless network:

```bash
nmcli device wifi connect "SSID" password "password"
```

Replace `SSID` and `password` with the network name and its password.

To disconnect a wireless interface:

```bash
nmcli device disconnect wlan0
```

Replace `wlan0` with the name of your wireless interface. You can find it using `nmcli device status`.

Enable or disable Wi-Fi:

```bash
nmcli radio wifi on
nmcli radio wifi off
```

### **Wired connections**

Ethernet connections are normally configured automatically using DHCP when a network cable is connected.

To activate or deactivate an existing connection:

```bash
nmcli connection up "Wired connection 1"
nmcli connection down "Wired connection 1"
```

Use `nmcli connection show` to find the correct connection name.

### **Configuring a static IP address**

NetworkManager normally obtains an IP address automatically through DHCP. If your network requires a static address, you can configure an existing connection manually.

First, identify the connection:

```bash
nmcli connection show
```

Configure the connection with a static IPv4 address:

```bash
sudo nmcli connection modify "Wired connection 1" \
    ipv4.method manual \
    ipv4.addresses 192.168.1.50/24 \
    ipv4.gateway 192.168.1.1 \
    ipv4.dns "192.168.1.1"
```

Replace the example address, gateway and DNS server with values appropriate for your network.

Activate the connection again to apply the changes:

```bash
sudo nmcli connection up "Wired connection 1"
```

To return to automatic DHCP configuration:

```bash
sudo nmcli connection modify "Wired connection 1" \
    ipv4.method auto \
    ipv4.addresses "" \
    ipv4.gateway "" \
    ipv4.dns ""
```

Then reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

### **Using nmtui**

If you prefer a menu-driven interface, NetworkManager includes `nmtui`.

Start it from a terminal:

```bash
nmtui
```

The interface allows you to:

- Activate and deactivate connections.
- Edit existing network profiles.
- Configure wireless and wired connections.
- Set static IP addresses and DNS servers.

This can be a convenient alternative to using `nmcli` directly.

## **systemd-networkd**

`systemd-networkd` is an alternative to NetworkManager. It is primarily intended for systems where network connections are configured through system files rather than a desktop network manager.

**Important:** Do not run NetworkManager and `systemd-networkd` to manage the same network interfaces. Switching network managers can interrupt your network connection. If you are connected remotely, make sure you have an alternative way to access the machine before proceeding.

### **Switching from NetworkManager**

Stop and disable NetworkManager:

```bash
sudo systemctl disable --now NetworkManager
```

Enable `systemd-networkd`:

```bash
sudo systemctl enable --now systemd-networkd
```

Enable systemd-resolved for DNS resolution:

```bash
sudo systemctl enable --now systemd-resolved
```

If your system does not already use the systemd-resolved stub resolver, configure `/etc/resolv.conf` to point to it:

```bash
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

This makes applications use systemd-resolved for DNS queries.

### **Identifying network interfaces**

List the available network interfaces:

```bash
networkctl
```

You can also use:

```bash
ip link
```

Example output:

```bash
IDX LINK    TYPE     OPERATIONAL SETUP
  1 lo      loopback carrier     unmanaged
  2 enp3s0  ether    routable    configured
  3 enp2s0  ether    off         unmanaged
```

Note the name of the interface you want to configure, such as `enp3s0`.

### **Configuring DHCP**

Create a network configuration file:

```bash
sudo mkdir -p /etc/systemd/network
sudo nano /etc/systemd/network/00-enp3s0.network
```

Replace `enp3s0` with your actual interface name.

For automatic DHCP configuration, use:

```bash
[Match]
Name=enp3s0

[Network]
DHCP=yes
```

Save the file and restart `systemd-networkd`:

```bash
sudo systemctl restart systemd-networkd
```

### **Configuring a static IP address**

To configure a static IPv4 address, use the following configuration:

```bash
[Match]
Name=enp3s0

[Network]
Address=192.168.1.50/24
DNS=192.168.1.1

[Route]
Gateway=192.168.1.1
```

Replace the example addresses with values appropriate for your network.

Restart `systemd-networkd` to apply the configuration:

```bash
sudo systemctl restart systemd-networkd
```

### **Checking network status**

Check the status of network interfaces:

```bash
networkctl status
```

Inspect a specific interface:

```bash
networkctl status enp3s0
```

Check the service status:

```bash
systemctl status systemd-networkd
```

For DNS troubleshooting, inspect systemd-resolved:

```bash
resolvectl status
```

## **Firewall**

MocaccinoOS includes the Linux kernel's `nftables` firewall framework and the `nft` userspace utility.

A firewall is not automatically configured simply because these components are installed. You can create your own ruleset according to the services running on your system.

### **Checking the firewall**

Check whether the nftables service is running:

```bash
systemctl status nftables
```

Display the currently active firewall rules:

```bash
sudo nft list ruleset
```

### **Configuring nftables**

The main configuration file is:

```bash
/etc/nftables.conf
```

You can edit it with:

```bash
sudo nano /etc/nftables.conf
```

The following example provides a basic incoming-traffic filtering policy for a typical desktop system using DHCP. It allows loopback traffic, established connections, ICMP traffic and DHCP replies. It also allows SSH connections on port 22.

```bash
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0;
        policy drop;

        # Allow loopback traffic
        iif lo accept

        # Allow established and related connections
        ct state established,related accept

        # Drop invalid packets
        ct state invalid drop

        # Allow ICMP and ICMPv6
        ip protocol icmp accept
        meta l4proto ipv6-icmp accept

        # Allow DHCPv4 client replies
        udp sport 67 udp dport 68 accept

        # Allow DHCPv6 client replies
        udp sport 547 udp dport 546 accept

        # Allow SSH connections
        tcp dport 22 accept
    }

    chain forward {
        type filter hook forward priority 0;
        policy drop;
    }

    chain output {
        type filter hook output priority 0;
        policy accept;
    }
}
```

**Important:** This is an example, not a universal firewall configuration. Remove the SSH rule if you do not need remote access, and add rules for any other services you intend to expose. Systems using VPNs, containers, network bridges or other networking configurations may need additional rules.

Before applying a restrictive firewall policy, make sure you understand which services your system needs. Incorrect rules can interrupt network access.

### **Enabling nftables**

After saving the configuration, check it for syntax errors:

```bash
sudo nft -c -f /etc/nftables.conf
```

If the configuration is valid, enable the service:

```bash
sudo systemctl enable --now nftables
```

Display the active ruleset:

```bash
sudo nft list ruleset
```

You can add rules to the `input` chain to allow additional services. Common examples include:

| Service | Port                                           |
| ------- | ---------------------------------------------- |
| SSH     | 22/tcp                                         |
| HTTP    | 80/tcp                                         |
| HTTPS   | 443/tcp                                        |
| FTP     | 21/tcp, plus the configured passive port range |
| Samba   | 445/tcp, plus other ports if required          |

Remember that allowing a port through the firewall does not automatically enable or configure the corresponding service.

## **Further reading**

- [NetworkManager documentation](https://networkmanager.dev/docs/)
- [systemd-networkd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-networkd.html)
- [systemd-resolved documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.html)
- [nftables documentation](https://wiki.nftables.org/)