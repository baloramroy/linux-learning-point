# SSH Key Management

## Introduction

SSH key management is the process of creating, storing, distributing, protecting, rotating, and removing SSH key pairs used for public key authentication.

Unlike password authentication, SSH key authentication relies on a pair of cryptographic keys:

* **Private Key** – Kept secret and stored securely on the client.
* **Public Key** – Shared with the SSH server.

When properly managed, SSH keys provide stronger security, enable passwordless authentication, and simplify automation. Because of these advantages, public key authentication has become the preferred authentication method for Linux servers, cloud platforms, and enterprise environments.

This article explains SSH key management concepts and the tools used to create and maintain SSH keys. The process of copying keys to remote servers will be covered in the next article.

---

## What is an SSH Key Pair?

An SSH key pair consists of two mathematically related keys.

```text
                    SSH Key Pair
                  ┌───────────────┐
                  │               │
                  │ Key Pair      │
                  │               │
                  └──────┬────────┘
                         │
          ┌──────────────┴──────────────┐
          │                             │
   Private Key                   Public Key
 (Keep Secret)                  (Share Freely)
```

The keys work together:

* The **private key** remains on the client.
* The **public key** is copied to one or more SSH servers.

During authentication, the server verifies that the client possesses the corresponding private key without the private key ever being transmitted across the network.

---

## Why Use SSH Keys?

SSH keys provide several advantages over password authentication.

Benefits include:

* Strong cryptographic authentication
* Passwordless login
* Protection against password guessing attacks
* Support for automation
* Faster authentication
* Easier integration with cloud platforms
* Secure access for Git repositories
* Support for multi-factor authentication

SSH keys are considered the industry standard for production Linux environments.

---

## Components of an SSH Key Pair

### Private Key

The private key is the most sensitive component.

Characteristics:

* Stored only on the client machine
* Must never be shared
* Used to prove identity
* Can be protected with a passphrase

Example filenames:

```text
id_rsa
id_ed25519
id_ecdsa
```

A compromised private key can allow unauthorized access to every server that trusts its corresponding public key.

---

### Public Key

The public key is derived from the private key.

Characteristics:

* Safe to distribute
* Stored on remote servers
* Used by the server to verify authentication
* Cannot be used to reconstruct the private key

Example filenames:

```text
id_rsa.pub
id_ed25519.pub
id_ecdsa.pub
```

---

## Supported Key Algorithms

OpenSSH supports several key algorithms.

#

### Ed25519

Ed25519 is the recommended algorithm for most modern systems.

Advantages:

* High security
* Fast key generation
* Fast authentication
* Small key size
* Excellent performance

Example:

```bash
ssh-keygen -t ed25519
```

Recommended for:

* New deployments
* Linux servers
* Cloud environments
* Developer workstations

#

### RSA

RSA has been widely used for many years.

Example:

```bash
ssh-keygen -t rsa -b 4096
```

Common key sizes:

* 2048 bits
* 3072 bits
* 4096 bits

Although RSA is still supported, Ed25519 is generally preferred for new deployments.

#

### ECDSA

ECDSA uses elliptic curve cryptography.

Example:

```bash
ssh-keygen -t ecdsa
```

ECDSA provides good performance but is less commonly recommended than Ed25519.

---

## Generating SSH Keys

SSH keys are generated using the `ssh-keygen` utility.

Basic syntax:

```bash
ssh-keygen
```

#

### Generate an Ed25519 Key

```bash
ssh-keygen -t ed25519
```

#

### Generate an RSA 4096-bit Key

```bash
ssh-keygen -t rsa -b 4096
```

#

### Specify a Custom Filename

```bash
ssh-keygen -t ed25519 -f ~/.ssh/server_key
```

#

### Add a Comment

Comments help identify the purpose of a key.

Example:

```bash
ssh-keygen -t ed25519 -C "admin@example.com"
```

The comment does not affect authentication.

---

## Key Generation Process

When `ssh-keygen` runs, it typically asks:

```text
Generating public/private ed25519 key pair.
Enter file in which to save the key:
```

If no filename is provided, the default location is used.

Next:

```text
Enter passphrase (empty for no passphrase):
```

Finally:

```text
Enter same passphrase again:
```

After successful generation:

```text
Your identification has been saved.
Your public key has been saved.
```

---

## Default Storage Location

SSH keys are usually stored in:

```text
~/.ssh/
```

Example:

```text
~/.ssh/
├── id_ed25519
├── id_ed25519.pub
├── id_rsa
├── id_rsa.pub
```

The `.ssh` directory will be discussed in detail in a later article.

---

## Understanding Passphrases

A passphrase encrypts the private key on disk.

Without the passphrase, the private key cannot be used.

Advantages:

* Additional layer of security
* Protects against stolen private keys

Disadvantages:

* User must enter the passphrase
* Automation may require an SSH agent

For administrator workstations, using a passphrase is strongly recommended.

---

## Viewing the Public Key

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Example output:

```text
ssh-ed25519 AAAAC3Nza... user@example
```

This is the key copied to remote servers.

---

## Displaying a Key Fingerprint

A fingerprint uniquely identifies an SSH key.

Display a fingerprint:

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

Example:

```text
256 SHA256:xxxxxxxxxxxxxxxxxxxxxxxx
```

Fingerprints help verify key identity.

---

## Changing a Passphrase

To change the passphrase protecting an existing private key:

```bash
ssh-keygen -p -f ~/.ssh/id_ed25519
```

The utility prompts for:

* Current passphrase
* New passphrase

The key itself is not regenerated.

---

## Creating Multiple SSH Keys

Users often maintain multiple key pairs.

Example:

```text
~/.ssh/
├── personal_ed25519
├── personal_ed25519.pub
├── github_ed25519
├── github_ed25519.pub
├── production_ed25519
├── production_ed25519.pub
```

Separate keys improve organization and security.

---

## SSH Key Lifecycle

SSH keys should be managed throughout their lifecycle.

```text
Generate
     │
     ▼
Store Securely
     │
     ▼
Deploy Public Key
     │
     ▼
Use for Authentication
     │
     ▼
Rotate Periodically
     │
     ▼
Remove When No Longer Needed
```

Proper lifecycle management reduces long-term security risks.

---

## Key Rotation

Key rotation is the process of replacing an existing key pair with a new one.

Reasons for rotation include:

* Routine security policy
* Suspected compromise
* Employee departure
* Expired organizational policy
* Algorithm upgrades

Regular rotation reduces the impact of compromised credentials.

---

## Revoking SSH Keys

A key should be removed immediately if:

* The private key is compromised.
* A device is lost.
* An employee leaves the organization.
* Access is no longer required.

Revoking a key typically involves removing the corresponding public key from the server.

---

## Protecting Private Keys

Private keys should:

* Never be emailed
* Never be shared
* Never be stored in public repositories
* Never be copied unnecessarily
* Be backed up securely
* Be protected with appropriate file permissions

A compromised private key should always be treated as a security incident.

---

## Common Mistakes

### Sharing the Private Key

Only the public key should be distributed.

The private key must remain confidential.

#

### Using One Key Everywhere

Using separate keys for different purposes reduces the impact of a compromised key.

#

### Ignoring Passphrases

Private keys without passphrases are easier to misuse if stolen.

#

### Losing the Private Key

If the private key is lost and no backup exists, access using that key is no longer possible.

#

### Forgetting Key Rotation

Long-lived keys increase security risk.

Periodic key rotation is recommended.

---

## Best Practices

* Prefer Ed25519 for new deployments.
* Use RSA 4096 only when compatibility requires it.
* Protect private keys with strong passphrases.
* Use separate keys for different environments.
* Rotate keys periodically.
* Remove unused keys promptly.
* Verify key fingerprints before deployment.
* Store backups securely.
* Never expose private keys in scripts or repositories.

---

## Summary

SSH key management is the foundation of secure public key authentication. It involves generating key pairs, protecting private keys, distributing public keys, rotating keys over time, and removing keys that are no longer needed.

By following proper key management practices, administrators can significantly improve the security of Linux systems while enabling convenient and secure passwordless authentication. In the next article, we will explore how to copy and deploy SSH public keys to remote servers using `ssh-copy-id` and manual methods.
