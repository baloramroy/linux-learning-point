# MOP: Enable and Configure NTP on RHEL

## 1. Objective
To configure NTP servers on a RHEL server using Chrony, enable the `chronyd` service, and verify time synchronization.

## 2. Prerequisites

- Root or sudo access to the RHEL server.
- Network connectivity to the DC1 NTP servers.

## 3. NTP Server Information

| NTP Server | IP Address |
|---|---|
| DC1 NTP Server 1 | `10.10.10.15` |
| DC1 NTP Server 2 | `10.10.10.16` |

## 4. Configuration Procedure

### **Step 1: Check Existing NTP Configuration**

- Open the Chrony configuration file:

  ```bash
  vim /etc/chrony.conf
  ```

- Check whether the following entries exist:

  ```bash
  pool 10.10.10.15 iburst
  pool 10.10.10.16 iburst
  ```

- If both entries exist, proceed to Step 3.
- If either entry is missing, add the missing entry and save the file.

### **Step 2: Save the Configuration**

- Ensure both DC1 NTP server entries are present in `/etc/chrony.conf`.

- Save and exit the file.

### **Step 3: Enable and Start Chrony Service**

- Enable Chrony to start automatically at system boot:

  ```bash
  systemctl enable chronyd
  ```

- Start the Chrony service:

  ```bash
  systemctl start chronyd
  ```

- Check the service status:

  ```bash
  systemctl status chronyd
  ```

- Expected status:

  ```text
  Active: active (running)
  ```

### **Step 4: Verify NTP Synchronization**

- Check the configured NTP sources:

  ```bash
  chronyc sources
  ```

  > Verify that the DC1 NTP servers are listed and that synchronization is working.

## 5. Verification Criteria

- Both DC1 NTP server entries are present in `/etc/chrony.conf`.
- The `chronyd` service is enabled and running.
- The configured NTP servers are visible in `chronyc sources`.
- A selected source is marked with `^*`, indicating the current synchronization source.

For additional synchronization verification, run:

```bash
chronyc tracking
```

Check that the system clock is synchronized.
