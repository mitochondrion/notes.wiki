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



