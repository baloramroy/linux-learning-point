# SSH Server Configuration (`/etc/ssh/sshd_config`)

## Introduction

The SSH server configuration file, **`/etc/ssh/sshd_config`**, is the primary configuration file used by the OpenSSH server (`sshd`). It controls how the SSH server listens for incoming connections, authenticates users, logs events, and enforces security policies.

Unlike the SSH client configuration (`~/.ssh/config`), which affects only outgoing connections from a client, the `sshd_config` file determines how remote clients connect **to** the server.

Every Linux system running an OpenSSH server uses this configuration file to define server behavior. Understanding its structure and commonly used directives is essential for Linux system administrators.

This article introduces the SSH server configuration file, explains its syntax, and covers the most commonly used configuration directives.

---

## What is `sshd_config`?

The `sshd_config` file contains configuration directives that control the behavior of the SSH daemon (`sshd`).

Default location:

```text
/etc/ssh/sshd_config
```

It controls:

* Listening ports
* Network interfaces
* Authentication methods
* Root login policy
* User access
* Logging
* Session settings
* Port forwarding
* X11 forwarding
* Keepalive settings
* Security options

---

## Client Configuration vs Server Configuration

| SSH Client                    | SSH Server                    |
| ----------------------------- | ----------------------------- |
| `~/.ssh/config`               | `/etc/ssh/sshd_config`        |
| Controls outgoing connections | Controls incoming connections |
| Per-user configuration        | System-wide configuration     |
| Used by the SSH client        | Used by the SSH daemon        |

---

## File Location

The server configuration file is usually located at:

```text
/etc/ssh/sshd_config
```

Some Linux distributions also include an additional configuration directory:

```text
/etc/ssh/sshd_config.d/
```

Files in this directory can be loaded using the `Include` directive.

---

## Configuration File Syntax

Each configuration line follows this format:

```text
Keyword Value
```

Example:

```text
Port 22
```

Comments begin with `#`.

Example:

```text
# Listen on the default SSH port
Port 22
```

Blank lines are ignored.

---

## Viewing the Configuration

Display the configuration file:

```bash
cat /etc/ssh/sshd_config
```

View with paging:

```bash
less /etc/ssh/sshd_config
```

Edit the file:

```bash
sudo vi /etc/ssh/sshd_config
```

---

## Common Configuration Directives

### Port

Defines the TCP port on which the SSH server listens.

Default:

```text
Port 22
```

Custom example:

```text
Port 2222
```

Changing the default port may reduce automated scanning noise, but it is **not** a substitute for proper security controls.

#

### ListenAddress

Specifies the network interface(s) on which the SSH server listens.

Example:

```text
ListenAddress 192.168.1.10
```

Listen on all interfaces:

```text
ListenAddress 0.0.0.0
```

IPv6 example:

```text
ListenAddress ::
```

#

### PermitRootLogin

Controls whether the root user can log in directly via SSH.

Example:

```text
PermitRootLogin no
```

Common values:

| Value                | Meaning                          |
| -------------------- | -------------------------------- |
| yes                  | Allow root login                 |
| no                   | Disable root login               |
| prohibit-password    | Allow only key-based root login  |
| forced-commands-only | Allow only forced-command logins |

For production systems, direct root login is generally disabled or restricted to key-based authentication.

#

### PasswordAuthentication

Enables or disables password authentication.

Enable:

```text
PasswordAuthentication yes
```

Disable:

```text
PasswordAuthentication no
```

When using SSH keys exclusively, administrators often disable password authentication.

#

### PubkeyAuthentication

Controls public key authentication.

Enable:

```text
PubkeyAuthentication yes
```

This is enabled by default on most systems.

#

### AuthorizedKeysFile

Specifies the location of authorized public keys.

Default:

```text
AuthorizedKeysFile .ssh/authorized_keys
```

Multiple locations may also be specified.

#

### PermitEmptyPasswords

Controls whether users with empty passwords may log in.

Recommended:

```text
PermitEmptyPasswords no
```

#

### MaxAuthTries

Specifies the maximum number of failed authentication attempts.

Example:

```text
MaxAuthTries 3
```

Reducing this value can help limit brute-force attempts.

#

### LoginGraceTime

Defines how long a user has to authenticate.

Example:

```text
LoginGraceTime 60
```

If authentication is not completed within the specified time, the connection is closed.

#

### ClientAliveInterval

Specifies how often the server sends keepalive messages to inactive clients.

Example:

```text
ClientAliveInterval 300
```

This sends a keepalive message every five minutes.

#

### ClientAliveCountMax

Defines how many unanswered keepalive messages are allowed.

Example:

```text
ClientAliveCountMax 2
```

If the client does not respond, the session is terminated.

#

### AllowUsers

Restricts SSH access to specific users.

Example:

```text
AllowUsers admin backup
```

Only the listed users can log in.

#

### DenyUsers

Blocks specific users.

Example:

```text
DenyUsers guest test
```

#

### AllowGroups

Allows only members of specific groups.

Example:

```text
AllowGroups sysadmin sshusers
```

#

### DenyGroups

Blocks members of specific groups.

Example:

```text
DenyGroups interns
```

#

### X11Forwarding

Controls X11 forwarding.

Enable:

```text
X11Forwarding yes
```

Disable:

```text
X11Forwarding no
```

Disable it unless graphical forwarding is required.

#

### AllowTcpForwarding

Controls SSH TCP port forwarding.

Enable:

```text
AllowTcpForwarding yes
```

Disable:

```text
AllowTcpForwarding no
```

#

### GatewayPorts

Controls whether remote forwarded ports are accessible from external hosts.

Example:

```text
GatewayPorts no
```

#

### LogLevel

Controls SSH logging verbosity.

Example:

```text
LogLevel INFO
```

Other common values include:

* QUIET
* FATAL
* ERROR
* VERBOSE
* DEBUG
* DEBUG2
* DEBUG3

Higher debug levels are mainly used for troubleshooting.

#

### Banner

Displays a message before user authentication.

Example:

```text
Banner /etc/issue.net
```

Often used to display legal notices or login warnings.

#

### UseDNS

Controls whether reverse DNS lookups are performed.

Example:

```text
UseDNS no
```

Disabling reverse DNS lookups may reduce login delays in some environments.

---

## Testing the Configuration

Always validate the configuration before restarting the SSH service.

```bash
sudo sshd -t
```

If no output is displayed, the configuration syntax is valid.

Display the effective server configuration:

```bash
sudo sshd -T
```

This shows the active configuration after processing defaults and included files.

---

## Applying Configuration Changes

Reload the configuration without terminating existing sessions:

```bash
sudo systemctl reload sshd
```

Restart the service if necessary:

```bash
sudo systemctl restart sshd
```

Verify the service status:

```bash
sudo systemctl status sshd
```

---

## Example Configuration

```text
Port 22
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
LoginGraceTime 60
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers admin backup
X11Forwarding no
AllowTcpForwarding yes
LogLevel INFO
```

This example:

* Uses the default SSH port
* Disables direct root login
* Disables password authentication
* Enables public key authentication
* Limits failed login attempts
* Restricts access to specific users
* Disables X11 forwarding
* Enables TCP forwarding
* Uses standard logging

---

## Common Problems

### Syntax Errors

Always validate:

```bash
sudo sshd -t
```

before reloading or restarting the service.

#

### Locked Out After Configuration Changes

Before closing an active SSH session:

1. Open a second SSH session.
2. Test that the new configuration works.
3. Only then close the original session.

This practice helps prevent accidental lockouts.

#

### Wrong Port Configuration

If the SSH port changes:

```text
Port 2222
```

Clients must connect using:

```bash
ssh -p 2222 user@server
```

#

### Disabling All Authentication Methods

If both password authentication and public key authentication are disabled, no users will be able to authenticate.

Always verify that at least one valid authentication method remains available.

---

## Security Best Practices

* Disable direct root login whenever possible.
* Prefer public key authentication over passwords.
* Disable password authentication after confirming SSH keys work correctly.
* Restrict SSH access using `AllowUsers` or `AllowGroups`.
* Limit failed authentication attempts.
* Disable unnecessary features such as X11 forwarding if not required.
* Display a legal login banner when organizational policy requires it.
* Test configuration changes before applying them.
* Keep OpenSSH updated with the latest security patches.

---

## Common Mistakes

* Editing `ssh_config` instead of `sshd_config`.
* Restarting the SSH service without validating the configuration.
* Closing the current SSH session before testing a new one.
* Disabling every authentication method.
* Forgetting to specify the new port when connecting after changing it.
* Leaving unused features enabled.

---

## Summary

The `sshd_config` file is the central configuration file for the OpenSSH server. It controls how the SSH daemon accepts connections, authenticates users, logs activity, and enforces security policies. By understanding its syntax and commonly used directives, administrators can configure SSH servers that are both secure and reliable.

In the next article, we will explore **SSH Logging and Troubleshooting**, where you'll learn where SSH logs are stored, how to diagnose connection failures, interpret common error messages, and use debugging tools to resolve SSH-related issues.
