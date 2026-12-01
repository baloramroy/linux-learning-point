# Host Verification

## Introduction

One of the most important security features of SSH is **host verification**. Before an SSH client trusts a remote server, it must verify that the server is actually the system it claims to be.

Host verification protects users from connecting to malicious systems pretending to be legitimate servers. It is one of SSH's primary defenses against **Man-in-the-Middle (MITM)** attacks.

When an SSH client connects to a server for the first time, it verifies the server's identity using its **host key**. If the server is trusted, its host key is stored locally so that future connections can verify that the server's identity has not changed.

This article explains SSH host verification, host keys, fingerprints, the `known_hosts` file, and common host verification issues.

---

## What is Host Verification?

Host verification is the process of confirming the identity of an SSH server before establishing a trusted connection.

Instead of asking:

> "Who is the user?"

Host verification asks:

> "Is this really the server I intended to connect to?"

This protects users from accidentally connecting to fake or compromised servers.

---

## Why Host Verification is Important

Imagine you are connecting to:

```text
192.168.1.20
```

Without host verification, an attacker could impersonate that server.

Your SSH client might unknowingly send authentication requests to the attacker's system.

SSH prevents this by verifying the server's identity before authentication begins.

Benefits include:

* Prevents server impersonation
* Detects unexpected server changes
* Protects against MITM attacks
* Builds trust between clients and servers

---

## What is a Host Key?

A **host key** is a cryptographic key pair that uniquely identifies an SSH server.

Like user authentication keys, a host key consists of:

* Private host key
* Public host key

The **private host key** remains on the server.

The **public host key** is shared with clients during the SSH connection process.

Each SSH server has its own unique host key.

---

## Host Keys vs User Keys

Although both use public key cryptography, they serve different purposes.

| Host Keys                     | User Keys                       |
| ----------------------------- | ------------------------------- |
| Identify the server           | Identify the user               |
| Stored on the server          | Stored on the client            |
| Used during host verification | Used during user authentication |
| One set per server            | One or more sets per user       |

---

## Default Host Key Location

Host keys are stored on the SSH server.

Common location:

```text
/etc/ssh/
```

Example:

```text
/etc/ssh/
├── ssh_host_ed25519_key
├── ssh_host_ed25519_key.pub
├── ssh_host_rsa_key
├── ssh_host_rsa_key.pub
├── ssh_host_ecdsa_key
└── ssh_host_ecdsa_key.pub
```

Files without `.pub` are private keys.

Files ending in `.pub` are public keys.

---

## First Connection to a Server

When connecting to a server for the first time:

```bash
ssh admin@192.168.1.20
```

SSH displays a message similar to:

```text
The authenticity of host '192.168.1.20 (192.168.1.20)' can't be established.
ED25519 key fingerprint is SHA256:XXXXXXXXXXXXXXXXXXXXXXXX.

Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This means:

* The server is unknown.
* No trusted host key exists.
* SSH requires user confirmation.

If you trust the server, type:

```text
yes
```

SSH then stores the server's public host key in the `known_hosts` file.

---

## The known_hosts File

The SSH client stores trusted server host keys in:

```text
~/.ssh/known_hosts
```

Each user maintains their own `known_hosts` file.

Example:

```text
192.168.1.20 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...
```

Every entry represents a trusted server.

On future connections, SSH compares the server's presented host key with the stored one.

---

## Host Verification Process

The verification process can be summarized as follows:

```text
           SSH Client                         SSH Server
                │                                  │
                │──────── Connect ────────────────►│
                │                                  │
                │◄────── Host Public Key ──────────│
                │                                  │
                │ Check known_hosts                │
                │                                  │
        ┌───────┴────────┐
        │                │
     Match            No Match
        │                │
        ▼                ▼
 Continue         Display Warning
 Connection
```

---

## What is a Fingerprint?

A **fingerprint** is a short, unique representation of a server's public host key.

Instead of displaying the entire public key, SSH shows its fingerprint.

Example:

```text
SHA256:QxW2L3nK8yM1hT7G5PqJvB8z4YxR6A9bCdEfGhIjKlM
```

Fingerprints make it easier to verify server identity.

---

## Why Fingerprints Matter

Administrators often publish server fingerprints through trusted channels.

Before accepting a new server, compare the displayed fingerprint with the official fingerprint.

If they match:

* The server is likely genuine.

If they differ:

* The server may have changed.
* The server may have been reinstalled.
* A MITM attack may be occurring.

Never ignore unexpected fingerprint changes without investigation.

---

## Viewing a Server's Host Fingerprint

On the SSH server:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Example output:

```text
256 SHA256:QxW2L3nK8yM1hT7G5PqJvB8z4YxR6A9bCdEfGhIjKlM
```

This fingerprint can be shared with users through a trusted communication channel.

---

## Viewing Known Hosts

Display the contents of the `known_hosts` file:

```bash
cat ~/.ssh/known_hosts
```

List the entries:

```bash
less ~/.ssh/known_hosts
```

Each line represents a previously trusted SSH server.

---

## Searching for a Host

Locate a specific host in the `known_hosts` file:

```bash
ssh-keygen -F 192.168.1.20
```

Example:

```text
# Host 192.168.1.20 found:
```

This confirms that the server already exists in the file.

---

## Removing a Host Entry

If a server's host key changes legitimately (for example, after reinstalling the operating system), remove the old entry.

Using `ssh-keygen`:

```bash
ssh-keygen -R 192.168.1.20
```

Example output:

```text
Host 192.168.1.20 found:
~/.ssh/known_hosts updated.
```

The next connection treats the server as new.

---

## Removing Entries Manually

Open the file:

```bash
vi ~/.ssh/known_hosts
```

Delete the appropriate line.

Save the file.

This approach is useful when multiple entries need to be reviewed.

---

## Host Key Changed Warning

If the server presents a different host key, SSH displays a warning similar to:

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

SSH refuses the connection because the server's identity no longer matches the trusted record.

Possible reasons include:

* Server reinstalled
* SSH host keys regenerated
* Hostname/IP reassigned
* DNS changes
* MITM attack

Always determine the reason before accepting the new host key.

---

## Strict Host Key Checking

SSH supports host key verification policies.

Example:

```bash
ssh -o StrictHostKeyChecking=yes admin@192.168.1.20
```

Options include:

| Value | Description                                                       |
| ----- | ----------------------------------------------------------------- |
| `yes` | Never accept unknown host keys automatically                      |
| `ask` | Ask the user before trusting a new host (default on many systems) |
| `no`  | Automatically accept new host keys (less secure)                  |

Using `StrictHostKeyChecking=no` should be limited to controlled environments such as testing or temporary automation where the risks are understood.

---

## Hashed known_hosts Entries

Some systems store hostnames in a hashed format.

Example:

```text
|1|aBcDeFgHi... ssh-ed25519 AAAAC3Nza...
```

Benefits:

* Conceals hostnames if the file is exposed
* Improves privacy

Hashed entries function the same way as plain-text entries.

---

## Common Problems

### Host Verification Failed

Example:

```text
Host key verification failed.
```

Possible causes:

* Incorrect `known_hosts` entry
* Server host key changed
* Corrupted `known_hosts`
* Wrong hostname or IP address

---

### Remote Host Identification Has Changed

This usually indicates that the server's host key differs from the stored key.

Do **not** ignore this warning without verifying the cause.

---

### Duplicate Host Entries

Multiple entries for the same server may exist.

Review the `known_hosts` file and remove outdated entries if necessary.

---

## Security Best Practices

* Verify fingerprints before trusting a new server.
* Never ignore unexpected host key warnings.
* Remove outdated host keys after legitimate server rebuilds.
* Keep the `known_hosts` file clean and up to date.
* Use trusted channels to distribute server fingerprints.
* Enable strict host verification for production environments.
* Investigate host key changes before reconnecting.

---

## Common Mistakes

* Automatically typing **yes** without verifying the fingerprint.
* Deleting the entire `known_hosts` file unnecessarily.
* Ignoring "REMOTE HOST IDENTIFICATION HAS CHANGED!" warnings.
* Disabling host verification permanently using `StrictHostKeyChecking=no`.
* Assuming every host key change indicates an attack without checking for legitimate infrastructure changes.

---

## Summary

Host verification is a core security feature of SSH that ensures clients connect to the correct server. SSH accomplishes this by using server host keys, storing trusted public keys in the `known_hosts` file, and comparing them during every connection. Fingerprints provide a convenient way to verify server identity, while warnings about changed host keys help protect against impersonation and man-in-the-middle attacks.

Understanding host verification is essential for securely managing SSH connections and forms the foundation for more advanced SSH security practices. The next article will explore **SSH Client Configuration**, where you'll learn how to simplify and customize SSH connections using the `~/.ssh/config` file.
