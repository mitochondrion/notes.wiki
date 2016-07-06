#H4X021N9
###Route iPad through Charles Proxy
* Connect both machines to same network
* Set proxy on iPad to same IP as machine where Charles is running on port 8888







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