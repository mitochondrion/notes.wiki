# Install (OSX)
```shell
brew update
brew install mysql
```

# Start/stop as launchd-managed daemon (OSX)
```bash
brew services start mysql
brew services stop mysql
```

# Start/Stop as process
```bash
mysql.service start
mysql.service stop
```

# Change password
```
SET PASSWORD FOR 'user'@'localhost' = PASSWORD('MyNewPass');
```