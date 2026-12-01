# SSH Client Configuration (`~/.ssh/config`)

## Introduction

The SSH client configuration file (`~/.ssh/config`) allows users to customize how the SSH client behaves when connecting to remote systems.

Instead of repeatedly specifying usernames, ports, identity files, and other connection options on the command line, these settings can be stored in a configuration file. This simplifies SSH usage, reduces typing errors, and makes managing multiple remote servers much easier.

The configuration stored in `~/.ssh/config` applies **only to the current user**. Each user on a Linux system can maintain their own independent SSH client configuration.

This article introduces the SSH client configuration file, its syntax, common directives, and best practices.

---

# What is `~/.ssh/config`?

The SSH client configuration file is located at:

```text
~/.ssh/config
```

This file contains client-side configuration options that are automatically applied whenever the `ssh` command is used.

It can define:

* Host aliases
* Usernames
* Ports
* Identity files
* Connection timeouts
* Proxy settings
* Forwarding options
* Compression
* Other SSH client behaviors

---

# Why Use SSH Client Configuration?

Without a configuration file, you may need to type:

```bash
ssh -i ~/.ssh/work_key -p 2222 admin@192.168.1.20
```

Every time you connect.

With a configuration file:

```bash
ssh webserver
```

The SSH client automatically applies all required settings.

Benefits include:

* Simpler commands
* Easier management of multiple servers
* Reduced typing mistakes
* Consistent connection settings
* Better automation

---

# Configuration File Location

## User Configuration

```text
~/.ssh/config
```

Applies only to the current user.

---

## System-Wide Configuration

```text
/etc/ssh/ssh_config
```

Applies to all users unless overridden by their personal configuration.

This article focuses on the user configuration file.

---

# File Format

The configuration file consists of blocks.

Each block begins with a `Host` directive.

Example:

```text
Host server01
    HostName 192.168.1.20
    User admin
```

The `Host` entry defines the alias used on the command line.

---

# Creating the Configuration File

If it does not exist:

```bash
touch ~/.ssh/config
```

Set proper permissions:

```bash
chmod 600 ~/.ssh/config
```

---

# Basic Host Configuration

Example:

```text
Host webserver
    HostName 192.168.1.20
    User admin
```

Now connect using:

```bash
ssh webserver
```

Instead of:

```bash
ssh admin@192.168.1.20
```

---

# Common Configuration Directives

## Host

Defines the alias.

Example:

```text
Host dbserver
```

---

## HostName

Specifies the actual hostname or IP address.

Example:

```text
HostName 10.10.10.15
```

---

## User

Specifies the remote username.

Example:

```text
User admin
```

---

## Port

Specifies the SSH port.

Example:

```text
Port 2222
```

---

## IdentityFile

Specifies the private key used for authentication.

Example:

```text
IdentityFile ~/.ssh/id_ed25519
```

---

## Compression

Enable SSH compression.

Example:

```text
Compression yes
```

---

## ConnectTimeout

Specify connection timeout.

Example:

```text
ConnectTimeout 10
```

---

## ServerAliveInterval

Send keepalive packets.

Example:

```text
ServerAliveInterval 60
```

This sends a keepalive packet every 60 seconds.

---

## ServerAliveCountMax

Specify how many unanswered keepalive packets are allowed.

Example:

```text
ServerAliveCountMax 3
```

---

## ForwardAgent

Enable SSH agent forwarding.

Example:

```text
ForwardAgent yes
```

This should only be enabled when necessary.

---

## StrictHostKeyChecking

Configure host verification.

Example:

```text
StrictHostKeyChecking ask
```

Common values:

* yes
* ask
* no

---

## UserKnownHostsFile

Specify an alternative `known_hosts` file.

Example:

```text
UserKnownHostsFile ~/.ssh/known_hosts
```

---

# Complete Example

```text
Host production
    HostName 192.168.10.25
    User admin
    Port 2222
    IdentityFile ~/.ssh/prod_key
    Compression yes
    ConnectTimeout 10
    ServerAliveInterval 60
```

Connect using:

```bash
ssh production
```

---

# Multiple Hosts

A single configuration file can manage many servers.

Example:

```text
Host web
    HostName 192.168.1.10
    User admin

Host database
    HostName 192.168.1.20
    User dbadmin

Host backup
    HostName backup.example.com
    User backup
```

Connect using:

```bash
ssh web
ssh database
ssh backup
```

---

# Wildcards

Host patterns can use wildcards.

Example:

```text
Host *.lab
    User admin
    Port 2222
```

Matches:

* web.lab
* db.lab
* mail.lab

---

# Default Configuration

The wildcard `*` matches all hosts.

Example:

```text
Host *
    Compression yes
    ServerAliveInterval 60
```

These settings apply to every SSH connection unless overridden by a more specific host block.

---

# Configuration Processing Order

The SSH client processes configuration in the following order:

1. Command-line options
2. User configuration (`~/.ssh/config`)
3. System configuration (`/etc/ssh/ssh_config`)
4. Built-in defaults

More specific settings take precedence over general ones.

---

# Testing the Configuration

Display the effective configuration for a host:

```bash
ssh -G production
```

This prints the configuration after all settings have been resolved.

---

# Verifying the Configuration File

Check the file contents:

```bash
cat ~/.ssh/config
```

Or edit it:

```bash
vi ~/.ssh/config
```

---

# File Permissions

Recommended permissions:

```text
~/.ssh/config      600
```

Verify:

```bash
ls -l ~/.ssh/config
```

Example:

```text
-rw------- 1 admin admin ...
```

Incorrect permissions may expose sensitive configuration details.

---

# Common Problems

## Wrong Alias

Configuration:

```text
Host webserver
```

Correct command:

```bash
ssh webserver
```

Typing:

```bash
ssh web
```

will not match unless a `Host web` entry exists.

---

## Incorrect Indentation

Although indentation is not required, it improves readability.

Example:

```text
Host production
    User admin
    HostName 192.168.1.20
```

---

## Wrong Identity File

If the specified private key does not exist:

```text
IdentityFile ~/.ssh/prod_key
```

Authentication will fail.

Verify the file exists:

```bash
ls ~/.ssh/prod_key
```

---

## Incorrect Port

If the server listens on port 2222 but the configuration specifies 22, the connection will fail.

Always verify the correct port.

---

## Duplicate Host Entries

If multiple `Host` blocks use the same alias, the resulting behavior may not be what you expect.

Use unique aliases.

---

# Security Best Practices

* Use meaningful host aliases.
* Store private keys in the default `.ssh` directory when possible.
* Keep the configuration file readable only by its owner.
* Use separate identity files for different environments.
* Avoid using `StrictHostKeyChecking no` in production.
* Organize large configuration files with comments.
* Review configuration periodically and remove obsolete entries.

---

# Common Mistakes

* Forgetting to set file permissions to `600`.
* Reusing the same alias for multiple servers.
* Hardcoding incorrect usernames.
* Specifying the wrong private key.
* Assuming changes affect other users (they only apply to the current user).
* Using IP addresses as aliases instead of descriptive names.

---

# Best Practices for Large Environments

For users who manage many servers:

* Group related hosts with comments.
* Use descriptive aliases such as `web-prod`, `db-prod`, and `backup-dev`.
* Use wildcard blocks for shared settings.
* Keep production and development environments separate.
* Maintain one identity file per environment when practical.

---

# Summary

The `~/.ssh/config` file allows users to customize SSH client behavior and simplify connections to remote systems. By defining host aliases, usernames, ports, identity files, and other connection options, users can replace long SSH commands with short, memorable aliases while maintaining consistent connection settings.

Proper use of the SSH client configuration file improves productivity, reduces configuration errors, and makes managing multiple servers significantly easier. In the next article, we will explore **SSH Server Configuration (`/etc/ssh/sshd_config`)**, where you'll learn how to configure and secure the SSH server itself.
