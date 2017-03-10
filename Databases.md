# SQLite3
SQLite3 is the default provider in PiggyAuth, and does not require any setup. However, if the .db file is not created in PiggyAuth's folder, make sure you have php_sqlite3 in your bin folder.

# MySQL
To enable MySQL, set `database: sqlite3` to `database: mysql`, and edit these lines below to match your MySQL Server's information. MySQL can be used to link accounts with another server together with yours, given that the other server is using the same MySQL server as you. 
```
mysql:
  host: host
  user: user
  name: name
  password: password
  port: 3306
```