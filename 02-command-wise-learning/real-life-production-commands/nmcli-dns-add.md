### To modify only DNS, use `nmcli con mod` to set the `ipv4.dns` field. The core command is as follows:

```bash
nmcli con mod "<connection-name>" ipv4.dns "8.8.8.8 1.1.1.1"
```

### Key Operations

- **Replace existing DNS** (overwrites all previously set DNS):
  ```bash
  nmcli con mod "Wired connection 1" ipv4.dns "8.8.8.8 1.1.1.1"
  ```
  > Multiple DNS servers can be separated by spaces or commas.

- **Append DNS** (retains existing entries, adds new ones):
  ```bash
  nmcli con mod "Wired connection 1" +ipv4.dns "9.9.9.9"
  ```
  > The `+` prefix indicates append rather than replace.

- **Remove specific DNS**:
  ```bash
  nmcli con mod "Wired connection 1" -ipv4.dns "9.9.9.9"
  ```
  > The `-` prefix indicates removal of the specified entry.

### Important Notes

- If the connection uses DHCP, simply modifying `ipv4.dns` may still result in DHCP-assigned DNS being used. You need to additionally set:
  
  ```bash
  nmcli con mod "Wired connection 1" ipv4.ignore-auto-dns yes
  ```
  
  This prevents DHCP from overwriting your manually configured DNS.

### Apply Changes

- `con mod` only modifies the configuration file and does not take effect immediately. You must reactivate the connection:
  
  ```bash
  nmcli con up "Wired connection 1"
  ```

### Verify

- Run
  ```bash
  nmcli -f ipv4.dns,ipv4.ignore-auto-dns con show "Wired connection 1"
  ```
- Or check the effective DNS:
  ```bash
  cat /etc/resolv.conf
  ```
