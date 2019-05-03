# Homebrew maintenance
```
brew update
brew cleanup
brew doctor
brew prune
brew upgrade [package]
```

# Remote Login (SSH) Address
```
dns-sd -B _ssh._tcp
```

# Restart Spotlight Indexer
```
sudo mdutil -E /
```

# Sleep display only
```
pmset displaysleepnow
```

# QuarantineEvents DB
Dump:
```
sqlite3 ~/Library/Preferences/com.apple.LaunchServices.QuarantineEventsV* 'select LSQuarantineDataURLString from LSQuarantineEvent'
```
Clear:
```
sqlite3 ~/Library/Preferences/com.apple.LaunchServices.QuarantineEventsV* 'delete from LSQuarantineEvent'
```