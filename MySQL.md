# Install (OSX)
```shell
brew update
brew install mysql
```

# Start/stop as launchd-managed daemon (OSX)
```bash
brew services start mysql
brew services stop mysql
brew services restart mysql
```

# Start/Stop as process
```bash
mysql.service start
mysql.service stop
```

# Check status
```bash
mysqladmin -u root -p status
```
Or if you are managing services with Homebrew:
```bash
brew services list
```

# Process metrics
```sql
SHOW FULL PROCESSLIST;
SHOW ENGINE INNODB STATUS[\G];
```
To enable full status logging to file (`innodb_status.<PID>` in MySQL data dir), update `/etc/my.cnf` with this line:
```
innodb-status-file=1
```

# Change password
```
SET PASSWORD FOR 'user'@'localhost' = PASSWORD('MyNewPass');
```

# Change port (or other default config)
Create file `/etc/my.cnf`:
```
[client]
port = 3307
[mysqld]
port = 3307
bind-address = 127.0.0.1
[mysqld_safe]
[mysqldump]
[mysql]
[isamchk]
```