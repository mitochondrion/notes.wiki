##Response Conversion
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

