#H4X021N9
###Route iPad through Charles Proxy
* Connect both machines to same network
* Set proxy on iPad to same IP as machine where Charles is running on port 8888

#GIT
###Clean local branches
```
  git branch
  git co develop
  git branch --merged
  git branch -d [MERGED BRANCH TO DELETE]
  git branch --no-merged
  git branch -D [UN-MERGED BRANCH TO DELETE]
```
* http://railsware.com/blog/2014/08/11/git-housekeeping-tutorial-clean-up-outdated-branches-in-local-and-remote-repositories/

###Clean remote branches
```
  git fetch -p (OR git remote prune origin)
  git branch -r
  git branch -r --merged
  git push origin --delete [REMOTE BRANCH TO DELETE]
```

###List remote merged branches
* Merged
```
  for branch in `git branch -r --merged | grep -v HEAD`; do echo -e `git show --format="%ci %cr %an" $branch | head -n 1` \\t$branch; done | sort -r
```
* Un-merged
```
  for branch in `git branch -r --no-merged | grep -v HEAD`; do echo -e `git show --format="%ci %cr %an" $branch | head -n 1` \\t$branch; done | sort -r
```

###Remove a pushed /Pods folder
  git filter-branch --index-filter 'git rm --cached --ignore-unmatch Pods/*' --tag-name-filter cat -- --all
  git push --force

#UNIX/OS X
###netcat to log full request to localhost:port
```
  listener: nc -l [PORT] -v`
```

###Kernel resources (OSX only?)
* Processes
```
  sysctl -a | grep maxproc
  sudo sysctl -w kern.maxproc=2500
  sudo sysctl -w kern.maxprocperuid=2048
```
* Files Handles
```
  sysctl -a | grep files
  sudo sysctl -w kern.maxfiles=12288
  sudo sysctl -w kern.maxfilesperproc=10240
```
* Sockets
```
  sysctl -a | grep somax
  sudo sysctl -w kern.ipc.somaxconn=2048
  ulimit -n 10240
```

###Current File Handle Counts
```
  lsof | awk '{print $1}' | uniq -c | sort -rn | head`
```

###OSX Remote Login (SSH) Address
```
dns-sd -B _ssh._tcp
```

###Hammer Time
```
  while true; do ps aux | grep curl | wc -l; sleep .2; done
  while true; do curl -NSso /dev/null -w "%{http_code}\n" [ENDPOINT] >> /tmp/node_hammer_status & done
  time for i in {1..10000}; do curl -NSso /dev/null [ENDPOINT] & done
  psef curl | wc -l
```
###Overwrite previous line
* Append carriage return `"\r"` without a new line
* wipe out entire line with `"\x1b[2K\r"`

###Zombies
* `ps aux | awk '"[Zz]" ~ $8 { printf("%s, PID = %d\n", $8, $2); }'`

###Colors
```
      END = '\033[0m'

      GREY = '\033[90m'
      RED = '\033[91m'
      GREEN = '\033[92m'
      YELLOW = '\033[93m'
      BLUE = '\033[94m'
      MAGENTA = '\033[95m'
      CYAN = '\033[96m'

      BLACK = '\033[30m'
      D_RED = '\033[31m'
      D_GREEN = '\033[32m'
      D_YELLOW = '\033[33m'
      D_BLUE = '\033[34m'
      D_MAGENTA = '\033[35m'
      D_CYAN = '\033[36m'

      B_GREY = '\033[100m'
      B_RED = '\033[101m'
      B_GREEN = '\033[102m'
      B_YELLOW = '\033[103m'
      B_BLUE = '\033[104m'
      B_MAGENTA = '\033[105m'
      B_CYAN = '\033[106m'

      BOLD = '\033[1m'
      UNDERLINE = '\033[4m'
```

#ANDROID
###Manually install apk
* `~/Library/Android/sdk/platform-tools/adb`
* `adb install [path to .apk]`

###Manually launch emulator
* `~/Library/Android/sdk/tools/emulator -avd Nexus_6_API_23 -netspeed full -netdelay none -http-proxy http://127.0.0.1:8888 -port 5554`

####Push to JCenter
Create `local.properties` at top level:
```
sdk.dir=/Users/alex/Library/Android/sdk
bintray.user=username
bintray.apikey=apikey
bintray.gpg.password=password
```

JCenter repo:
`https://bintray.com/[user]/maven/[repo name]`

Push:
* For details see: https://inthecheesefactory.com/blog/how-to-upload-library-to-jcenter-maven-central-as-dependency/en
* Bump `libraryVersion` # in `AndroidSDK/[app name]/build.gradle`
* `./gradlew install`
* `./gradlew bintrayUpload`
 * Run with `--debug` if anything goes wrong
* Check the JCenter repo to make sure the upload worked.

Test:
Install the new version of the library from JCenter in a new app and test that Gradle can sync and that everything works.
* Make sure the JCenter repo is configured in the new project's `build.gradle`:
```
allprojects {
    repositories {
        ...
        maven {
            ...
            url 'https://dl.bintray.com/[username]/maven/'
        }
    }
}
```
* Make sure the package is configured in the new project's `app/build.gradle`:
```
dependencies {
    ...
    compile '[package]:[artifact]:[version, e.g. 0.1.2]'
}
```

###Clean gradle cache
* `rm -rf ~/.gradle/caches`
* `rm -rf [ProjectRoot]/.gradle`
* `[ProjectRoot]/gradlew assemble`

###Fixing Logcat in Android Studio
* Restart logcat (button on sidebar of Android Studio debugger panel)
* Change the log level to Debug (or anything else) and back to Verbose.
* Unplugging and plugging back in the device
* Running `adb kill-server && adb start-server`
* Close Android Studio and launch `ddms` on the command line.
* Restart Android Studio

#SQL
##Examples
* Most X of the Day
```
SELECT X, count(X) FROM some_table WHERE some_condition AND date_column between '2016-04-01 00:00:00' and '2016-04-01 23:59:00' GROUP BY X ORDER BY COUNT(X) DESC
```
* Top X of the day (Historical)
```
SELECT date, X, MAX(count)
FROM (SELECT DATE(date_column) as date, X, COUNT(X) as count
      FROM some_table
      WHERE some_condition
      GROUP BY DATE(date_column), symbol
      ORDER BY DATE(date_column) DESC, COUNT(X) DESC) as whatever
GROUP BY date
ORDER BY date DESC, count DESC
```
* Find containing
```
SELECT * FROM some_table WHERE some_column LIKE "%string to look for%"
```
* Rows per date
```
SELECT DISTINCT(DATE(date_column)), count(date_column) FROM some_table GROUP BY DATE(date_column)
```

#NODE
###Debug
* `npm install -g node-inspector`
* `node-debug bin/www`

#GROOVY
###Object to JSON
```
  import groovy.json.*
  new JsonBuilder(object).toPrettyString()
```

###ChildNode to XML
```
  import groovy.xml.XmlUtil
  groovy.xml.XmlUtil.serialize(node).toString()
```

#PYTHON
Stop urllib3 from spewing:
`requests.packages.urllib3.disable_warnings()`

#SWIFT
###Activity Indicator
```
var activityIndicator = UIActivityIndicatorView()
func initializeActivityIndicator() {
    activityIndicator.activityIndicatorViewStyle = UIActivityIndicatorViewStyle.WhiteLarge
    activityIndicator.color = UIColor.darkGrayColor()
    activityIndicator.center = self.view.center
    activityIndicator.hidesWhenStopped = true
    view.addSubview(activityIndicator)
}
```

##UITest examples
###Async assertions using NSPredicate
```
let firstCell = app.cells.elementBoundByIndex(0)

let predicateExists = NSPredicate(format: "exists == 1")
expectationForPredicate(predicateExists, evaluatedWithObject: firstCell, handler: nil)
waitForExpectationsWithTimeout(5, handler: nil)

let cells = app.cells
let predicateGreaterThanZero = NSPredicate(format: "count > 0")
expectationForPredicate(predicateGreaterThanZero, evaluatedWithObject: cells, handler: nil)
waitForExpectationsWithTimeout(5, handler: nil)
```