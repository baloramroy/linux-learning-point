The core difference between creating and modifying a connection lies in: **`add` is used to create a brand new configuration file from scratch, while `modify` is used to alter an existing configuration**. Regardless of which operation, after completion you must run `nmcli connection up` to make the changes take effect.

### Creating a New Static Connection

Use `nmcli connection add` to create a new connection from scratch, specifying the interface, connection name, and IP parameters in a single command:

```bash
nmcli connection add \
    type ethernet \
    ifname eth0 \
    con-name "static-eth0" \
    ipv4.method manual \
    ipv4 10.0.0.50/24 \
    gw4 10.0.0.1 \
    ipv4.dns "1.1.1.1,8.8.8.8"
```

**Activate the connection**:

```bash
nmcli connection up "static-eth0"
```

> Note: `ipv4.method manual` must be explicitly specified; otherwise DHCP will remain active.

### Modifying an Existing Connection

First confirm the connection name, then use `nmcli connection modify` to change the IP configuration:


**View existing connections**
```bash
nmcli connection show
```

**Modify to static IP**
```bash
nmcli connection modify "Wired connection 1" \
    ipv4.method manual \
    ipv4.addresses 192.168.1.100/24 \
    ipv4.gateway 192.168.1.1 \
    ipv4.dns "8.8.8.8,8.8.4.4"
```

**Reactivate the connection**:

```bash
nmcli connection up "Wired connection 1"
```

### Key Differences Summary

| Operation | Command | Purpose |
|------|------|------|
| Create | `nmcli connection add` | Generate a brand new connection profile |
| Modify | `nmcli connection modify` | Change settings of an existing profile |
| Apply | `nmcli connection up` | Activate configuration, make changes take effect |

**Common mistake**: After running `modify`, the configuration is only saved and not applied immediately; you must execute `connection up` for it to take effect.
