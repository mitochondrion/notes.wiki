#H4X021N9
###Route iPad through Charles Proxy
* Connect both machines to same network
* Set proxy on iPad to same IP as machine where Charles is running on port 8888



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