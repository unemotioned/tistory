# MySQL

Predecessor of [MariaDB](https://mariadb.org/).

## See also

- [mysql.com](https://www.mysql.com/)

## Table of contents

- [Installation](#installation)
- [Initial setup](#initial-setup)
- [Start database](#start-database)
- [Connect to root](#connect-to-root)
- [Create database](#create-database)
- [Create user](#create-user)
- [Privilege](#privilege)
- [Root user's password](#root-users-password)
- [Drop](#drop)

---

## Installation

```sh
sudo apt install mysql-server mysql-client mysql-common
```

---

## Initial setup

```sh
sudo mysql_secure_installation
```

- **password validation**: `n`
- All the others: `y`

---

## Start database

- Check services:

```sh
systemctl status mysql
```

- Start:

```sh
systemctl start mysql
```

- Stop:

```sh
systemctl stop mysql
```

- Restart:

```sh
systemctl restart mysql
```

---

## Connect to root

User name and password in one line.

```sh
mysql -u root -p<password>
```

> [!IMPORTANT]
> No space between `-p` option and password.

---

## Create database

```sql
CREATE DATABASE <db_name>;
```

- List Databases:

```sql
SHOW DATABASES;
```

- Show Current Database:

```sql
SELECT DATABASE();
```

---

## Create user

```sql
CREATE USER '<user_name>'@'localhost' IDENTIFIED BY '<password>';
```

- List Users:

```sql
SELECT user, host FROM mysql.user;
```

---

## Privilege

Grant every privilege on a specific DB:

```sql
GRANT ALL PRIVILEGES ON <db_name>.* TO '<user_name>'@'localhost';
```

Apply changes:

```sql
FLUSH PRIVILEGES;
```

## Root user's password

After fresh install when there was no prompt to set root PW and now you can't
use MySQL.

Start MySQL with sudo:

```sh
sudo mysql
```

At the `mysql>` prompt, change root's password and apply changes:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '<new_password>';
FLUSH PRIVILEGES;
```

---

## Drop

- Drop Database:

```sql
drop database <db_name>;
```

- Drop User:

```sql
drop user '<user_name>'@'localhost';
```
