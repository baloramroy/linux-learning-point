- list password expiry date:
  ```bash
  chage -l username
  ```

- Set maximum password age (days):
  ```bash
  chage -M 90 username
  ```

- Set minimum days between password changes:
  ```bash
  chage -m 7 username
  ```

- Force password change on next login:
  ```bash
  chage -d 0 username
  ```

- Disable password expiration (set to never expire):
  ```bash
  chage -M -1 username
  ```

- Turns off password aging
  ```bash
  passwd -x -1 username
  ```

- Last password change paramter modify:
  ```bash
  chage -d 2025-12-10 username
  ```