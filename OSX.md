## Restart Spotlight Indexer
```bash
sudo mdutil -E /
```

## Sleep display only
```bash
pmset displaysleepnow
```

## Restart CoreAudio daemon
```bash
ps aux | grep 'coreaudio[d]' | awk '{print $2}' | xargs sudo kill
```

## Nuke touch bar
```bash
pkill "Touch Bar agent"
killall "ControlStrip"
```

## Clear out old XCode simulator data
```bash
xcrun simctl delete unavailable
```
## "Overclock" mouse tracking speed
```bash
defaults read -g com.apple.mouse.scaling
defaults write -g com.apple.mouse.scaling 5.0
```

## Homebrew maintenance
General maintenance:
```bash
brew update
brew cleanup -s
brew doctor
brew upgrade [package]
```
List all symlinks for package:
```
brew unlink PACKAGE --dry-run | xargs ls -l
```

If you get the following:
```
Error: Cask 'jce-unlimited-strength-policy' is unreadable: undefined method `undent' for #<String:0x00007ff4c81c6988>
```
Then edit the offending cask file. Ex:
```
/usr/local/Caskroom/jce-unlimited-strength-policy/.metadata/1.8/20170711201737.462/Casks/jce-unlimited-strength-policy.rb
```
Make the following change:
```
-  caveats <<-EOS.undent
+  caveats <<~EOS
```
Or uninstall the formula altogether:
```bash
brew cask uninstall jce-unlimited-strength-policy
```

## Remote Login (SSH) Address
```bash
dns-sd -B _ssh._tcp
```

## QuarantineEvents DB
Dump:
```bash
sqlite3 ~/Library/Preferences/com.apple.LaunchServices.QuarantineEventsV* 'select LSQuarantineDataURLString from LSQuarantineEvent'
```
Clear:
```bash
sqlite3 ~/Library/Preferences/com.apple.LaunchServices.QuarantineEventsV* 'delete from LSQuarantineEvent'
```

## NotificationCenter DB
Find:
```bash
find /private/var/folders/ -name "com.apple.notificationcenter" 2>/dev/null
# Ex: /private/var/folders/6g/qhhc6s2d5rq673rm5hlk9mqw0000gn/0/com.apple.notificationcenter
```
Clear:
```bash
tables="delivered displayed record requests snoozed"
for table in $tables; do
  sqlite3 /private/var/folders/.../com.apple.notificationcenter/db2/db "delete from $table"
done
```