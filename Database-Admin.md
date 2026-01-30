Database Admin
---

# Change Root password

1. Run `sudo mysql_secure_installation` and follow the steps. Select `Yes` when it says, it is okay to select `n`.
2. This will enable DB access from the IDE.
3. If you use `sudo mariadb -u root -p`, this will still work without password. But, 'mariadb -u root -p' will not unless you specify the password.