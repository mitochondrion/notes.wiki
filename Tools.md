# Chromedriver options
### Some Useful Arguments
- `allow-insecure-localhost`
- `ignore-certificate-errors`
- `window-size=1280,720`
- `start-maximized`
- `headless`
- `auto-open-devtools-for-tabs`
### Some Useful Preferences
- `download`
  - `{ "prompt_for_download": false, "default_directory": "/tmp/wherever/" }`
- `browser`
  - `{ "set_download_behavior": { "behavior": "allow" } }`
- `devtools`
```
{
  "preferences": {
    "currentDockState": "bottom",
    "network_log.preserve-log": true,
    "preserveConsoleLog": '"true"'
}
```

# Programming Languages for Science
| | Python | R | Julia | C/C++ | FORTRAN | SAS/SPSS/Stata/Matlab |
|-|-|-|-|-|-|-|
| Easy to learn, hard to screw up |✅|⚠️|✅|❌|❌|✅|
| Ecosystem/Libraries/Packages |✅|✅|❌|✅|❌|❌|
| Flexibility |✅|❌|⚠️|✅|❌|❌|
| Community |✅|✅|❌|✅|❌|❌|
| C interop |✅|✅|✅|✅|⚠️|⚠️|
| Portable |✅|✅|✅|❌|⚠️|✅|
| FOSS |✅|✅|✅|✅|✅|❌|

# Tools list
### Online Tools
- https://www.howsmyssl.com/a/check
- https://www.sslshopper.com/ssl-checker.html
- https://jsonlint.com/
- https://www.webpagefx.com/web-design/hex-to-rgb/
- https://crontab.guru/
- https://www.planttext.com/
- https://www.draw.io/
- https://docs.google.com/draw

### JVM Diagnostics
* jvisualvm
  * https://visualvm.github.io/
* Java Flight Recorder
* Spring Actuator
* jstack
* `jconsole <process-id>`

### Monitoring
* DataDog
* New Relic 
* graphite/grafana/collectD/statsD
  * Docker compose: https://github.com/tvillaluz/synthesize

### Analytics
* Metabase

### Logging
* ELK (Elastic Search, Logstash, Kibana)
* Google BigQuery
* Splunk

### DB Stuff
* SequelPro
* RDM
* Percona

### Debuggers
* node-inspector

### Source Indexer
* OpenGrok

### Asset Pipeline
* Grunt/Bower
  * https://yellowpencil.com/blog/getting-started-with-grunt-bower-and-node-js/

### Style Guides
* Bootstrap Style Guide Boilerplate
  * https://github.com/kemie/Style-Guide-Boilerplate-Bootstrap-Edition