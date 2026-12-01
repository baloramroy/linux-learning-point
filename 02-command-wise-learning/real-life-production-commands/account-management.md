- Check Account & Password Expiration:
  ```bash
  chage -l username
  ```

- Lock user account:
  ```bash
  usermod -L username
  ```

- Remove account expiration (never expires):
  ```bash
  chage -E -1 username
  ```
  
- Expire immediately (set to a past date):
  ```bash
  chage -E 1970-01-02 username
  ```

