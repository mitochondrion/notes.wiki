## Response Conversion
### Object to JSON
```groovy
import groovy.json.*
new JsonBuilder(object).toPrettyString()
```

### ChildNode to XML
```groovy
import groovy.xml.XmlUtil
groovy.xml.XmlUtil.serialize(node).toString()
```

### Grails routes
```
grails url-mappings-report
```
