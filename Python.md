## Invoke python3 pip module
```bash
pip3 install [module]
python3 -m [module]

# e.g.:
pip3 install pylint
python3 -m pylint somefile.py
```

## Stop urllib3 from spewing
```python
requests.packages.urllib3.disable_warnings()
```

## Markdown from reddit post
Convert comment permalink to json:  
`https://www.reddit.com/r/geopolitics/comments/5bgwfj/culminating_analysis_of/`  
becomes  
`https://www.reddit.com/r/geopolitics/comments/5bgwfj.json`

Retrieve, extract, convert:
```python
# Get JSON from endpoint
import requests
response = requests.get("https://www.reddit.com/r/geopolitics/comments/5bgwfj.json")
json = response.json()

# Get selftext from JSON
selftext = json[0]['data']['children'][0]['data']['selftext']

# HTML decode selftext
import HTMLParser
selftext = HTMLParser.HTMLParser().unescape(selftext)

# Unescape line breaks
selftext = selftext.replace("\\n", "\n")

# Unescape unicode (unnecessary if retrieved via python because it's already a unicode string)
# selftext = unicode(selftext, 'unicode-escape')

print selftext
```

## Print a list of UNIX timestamp dates
```python
import datetime

for date in timestampList:
    print datetime.datetime.utcfromtimestamp(date).strftime('%Y%m%d') + ', ' + str(date)
```

## Filter csv file example
Single pass:
```python
filteredLines = [line for line in open('/tmp/mp3.txt') if int(line.split(',')[0]) > 100000]
output = ''.join(filteredLines) # Already has a line break because it was never stripped
outFile = open('bigMp3.txt', 'w')
outFile.write(output)
outFile.close()
```
More complex:
```python
rows = [line.rstrip('\n').split(',') for line in open('/tmp/mp3.txt')]
filteredLines = [','.join(row) for row in rows if int(row[0]) > 100000 and 'foo' in row[2]]
output = '\n'.join(filteredLines)
outFile = open('bigFooMp3.txt', 'w')
outFile.write(output)
outFile.close()
```