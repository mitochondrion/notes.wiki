## Debug
* `npm install -g node-inspector`
* `node-debug bin/www`

## Simple server
* `npm install express`
* `node ./app.js`
```javascript
// app.js
const express = require('express')
const bodyParser = require('body-parser')
const app = express()

var options = {
    inflate: true,
    limit: '100kb',
    type: '*/*'
}

// app.use(bodyParser.text(options));
app.use(bodyParser.raw(options));
// app.use(bodyParser.json())
// app.use(bodyParser.urlencoded({ extended: false }))

app.get(
    '/',
    function(req, res) {
        console.log('== GET == ' + new Date())
        console.log('URL: ' + req.originalUrl)
        console.log('QUERY: ' + JSON.stringify(req.query))
        // console.log('BODY: ' + JSON.stringify(req.body))
        console.log('BODY:\n' + req.body.toString())
        console.log('')
        res.send('Hello World!')
    }
)

app.post(
    '/',
    function(req, res) {
        console.log('== POST == ' + new Date())
        console.log('URL: ' + req.originalUrl)
        console.log('QUERY: ' + JSON.stringify(req.query))
        // console.log('BODY: ' + JSON.stringify(req.body))
        console.log('BODY:\n' + req.body.toString())
        console.log('')
        res.send('Hello World!')
    }
)

app.listen(3000, () => console.log('Example app listening on port 3000!'))
```