# Copying SSH Keys

## Introduction

After generating an SSH key pair, the next step is to install the **public key** on the remote SSH server. Once the public key has been added to the server, the user can authenticate using the corresponding private key instead of entering a password.

The public key is typically stored in the user's `authorized_keys` file on the remote server. During authentication, the SSH server checks this file to determine whether the client's public key is trusted.

This article explains the different methods of copying SSH public keys to remote servers and the permissions required for successful key-based authentication.

---

## How Public Key Authentication Works

Before learning how to copy a key, it is important to understand the authentication process.

```text
             Client Machine                        Remote Server
        ┌────────────────────┐               ┌────────────────────┐
        │                    │               │                    │
        │ Private Key        │               │ Public Key         │
        │ id_ed25519         │               │ authorized_keys    │
        │                    │               │                    │
        └─────────┬──────────┘               └─────────┬──────────┘
                  │                                    │
                  │  Authentication Request            │
                  ├───────────────────────────────────►│
                  │                                    │
                  │◄───────────────────────────────────┤
                  │      Challenge                     │
                  │                                    │
                  ├───────────────────────────────────►│
                  │  Signed Response                   │
                  │                                    │
                  │◄───────────────────────────────────┤
                  │ Authentication Successful          │
```

Only the **public key** is copied to the server.

The **private key always remains on the client machine**.

---

## Methods of Copying SSH Keys

OpenSSH provides several methods for installing public keys.

Common methods include:

* Using `ssh-copy-id` (Recommended)
* Manual installation
* Copying with `scp`
* Configuration management tools (Ansible, Puppet, etc.)

This article focuses on the first two methods.

---

## Method 1: Using ssh-copy-id (Recommended)

The easiest and safest method is to use `ssh-copy-id`.

Syntax:

```bash
ssh-copy-id user@server
```

Example:

```bash
ssh-copy-id admin@192.168.1.20
```

The utility performs the following tasks automatically:

* Connects to the remote server
* Creates the `.ssh` directory if necessary
* Creates the `authorized_keys` file if it does not exist
* Appends the public key
* Sets the correct file permissions

You may be prompted for the user's password one final time.

After successful installation, future logins can use public key authentication.

---

### Copy a Specific Public Key

If multiple public keys exist, specify the desired one.

Syntax:

```bash
ssh-copy-id -i public_key_file user@server
```

Example:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub admin@192.168.1.20
```

---

### Copy Keys Using a Custom SSH Port

If the SSH server listens on a non-default port:

```bash
ssh-copy-id -p 2222 admin@192.168.1.20
```

---

### Verify Successful Installation

After copying the key, test the connection.

```bash
ssh admin@192.168.1.20
```

If key authentication is configured correctly, SSH should log in without asking for the account password (unless the private key itself is protected with a passphrase).

---

## Method 2: Manual Installation

If `ssh-copy-id` is unavailable, the public key can be installed manually.

#

### Step 1: Display the Public Key

On the client machine:

```bash
cat ~/.ssh/id_ed25519.pub
```

Example output:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... admin@example
```

Copy the entire line.


### Step 2: Connect to the Remote Server

```bash
ssh admin@192.168.1.20
```


### Step 3: Create the .ssh Directory

If the directory does not exist:

```bash
mkdir -p ~/.ssh
```


### Step 4: Set Directory Permissions

```bash
chmod 700 ~/.ssh
```


### Step 5: Create the authorized_keys File

```bash
touch ~/.ssh/authorized_keys
```


## Step 6: Paste the Public Key

Append the copied public key.

Example:

```bash
echo "ssh-ed25519 AAAAC3Nza..." >> ~/.ssh/authorized_keys
```

Alternatively:

```bash
vi ~/.ssh/authorized_keys
```

Paste the public key on a new line and save the file.



### Step 7: Set File Permissions

```bash
chmod 600 ~/.ssh/authorized_keys
```

#

### Step 8: Exit the Server

```bash
exit
```

#

### Step 9: Test the Connection

```bash
ssh admin@192.168.1.20
```

If authentication succeeds, the public key has been installed correctly.

---

## Where Public Keys Are Stored

Public keys are stored in:

```text
~/.ssh/authorized_keys
```

Each line represents one trusted public key.

Example:

```text
ssh-ed25519 AAAAC3Nza...
ssh-rsa AAAAB3Nza...
```

Multiple keys may exist for the same user.

---

## The authorized_keys File

The `authorized_keys` file tells the SSH server which public keys are allowed to authenticate for a particular user.

During login:

1. The client presents its identity.
2. The server checks `authorized_keys`.
3. If a matching public key is found, authentication proceeds.

If no matching key exists, authentication fails.

---

## Required Permissions

SSH is strict about file permissions.

Incorrect permissions are one of the most common reasons for authentication failures.

Typical permissions are:

| Item              | Permission              |
| ----------------- | ----------------------- |
| Home directory    | 755 or more restrictive |
| `.ssh` directory  | 700                     |
| `authorized_keys` | 600                     |

Verify permissions:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Example:

```text
drwx------ 2 admin admin ...
-rw------- 1 admin admin ...
```

---

## Verify Ownership

Ownership is just as important as permissions.

Example:

```bash
ls -ld ~/.ssh
```

Expected:

```text
drwx------ admin admin
```

If ownership is incorrect:

```bash
chown -R admin:admin ~/.ssh
```

Replace `admin` with the appropriate username.

---

## Common Problems

### Permission Denied (publickey)

Example:

```text
Permission denied (publickey).
```

Possible causes:

* Public key not copied
* Incorrect permissions
* Incorrect ownership
* Wrong private key
* Wrong username

#

### Incorrect authorized_keys Permissions

Incorrect:

```text
-rwxrwxrwx
```

Correct:

```bash
chmod 600 ~/.ssh/authorized_keys
```

#

### Incorrect .ssh Directory Permissions

Incorrect:

```text
drwxrwxrwx
```

Correct:

```bash
chmod 700 ~/.ssh
```

#

### Wrong Public Key

Ensure the correct public key was installed.

Display the local public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Compare it with the entry in `authorized_keys`.

#

### Wrong Private Key

If multiple private keys exist, specify the correct one.

Example:

```bash
ssh -i ~/.ssh/work_key admin@192.168.1.20
```

---

## Verifying Authentication

Verbose mode helps determine whether SSH is attempting key authentication.

```bash
ssh -v admin@192.168.1.20
```

For more detailed information:

```bash
ssh -vv
```

Maximum debugging:

```bash
ssh -vvv
```

Look for messages indicating that a public key is being offered and accepted.

---

## Security Considerations

* Never copy your private key to the server.
* Copy only the public key.
* Protect private keys with strong file permissions.
* Remove unused public keys from `authorized_keys`.
* Review trusted keys periodically.
* Use separate keys for different users and environments.

---

## Common Mistakes

### Copying the Private Key

Only the public key (`*.pub`) should be copied to the server.

#

### Using Root Unnecessarily

Install keys for the user who will actually log in.

Avoid placing every public key under the root account unless administrative access specifically requires it.

#

### Incorrect File Permissions

Always verify:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

#

### Editing the Wrong User's Home Directory

Each user has a separate `authorized_keys` file.

Example:

```text
/home/admin/.ssh/authorized_keys
/home/developer/.ssh/authorized_keys
/root/.ssh/authorized_keys
```

Install the key in the correct user's home directory.

---

## Best Practices

* Prefer `ssh-copy-id` whenever possible.
* Install only public keys on servers.
* Use separate SSH keys for different environments.
* Periodically review and remove unused public keys.
* Verify permissions and ownership after installation.
* Use verbose mode when troubleshooting authentication failures.
* Keep a backup of important private keys in a secure location.

---

## Summary

Installing a public key on a remote server is a fundamental step in enabling SSH public key authentication. The recommended approach is to use `ssh-copy-id`, which automatically installs the public key and applies the correct permissions. When this utility is unavailable, the public key can be installed manually by creating the `.ssh` directory, configuring the `authorized_keys` file, and setting the required ownership and permissions.

Correct key installation, permissions, and ownership are essential for successful authentication. Understanding these concepts prepares you for the next topic, where we will explore the structure and purpose of the `~/.ssh` directory in detail.
