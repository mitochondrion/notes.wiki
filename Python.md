## Invoke python3 pip module
```bash
pip3 install [module]
python3 -m [module]

# e.g.:
pip3 install pylint
python3 -m pylint somefile.py
```

## Disable pylint warnings
Place a comment inside a block to disable a specific warning for that block
```python
# pylint: disable=C0321
```
Place at the top of the file to disable for entire file
```python
# pylint: disable=C
# pylint: disable=W
```

## Stop urllib3 from spewing
```python
requests.packages.urllib3.disable_warnings()
```

## Command line app skeleton
```python
import argparse

def main(
    string_positional_arg,
    int_positional_arg,
    no_arg_flag,
    flag_with_default,
    flag_without_default,
    list_positional_arg
):
    print('string_positional_arg={}\nint_positional_arg={}\nno_arg_flag={}\nflag_with_default={}\nflag_without_default={}\nlist_positional_arg={}'.format(string_positional_arg, int_positional_arg, no_arg_flag, flag_with_default, flag_without_default, list_positional_arg))

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description='Command description help text.')
    parser.add_argument('string_positional_arg', help='String positional arg help text')
    parser.add_argument('int_positional_arg', type=int, help='Int positional arg help text')
    parser.add_argument('-no_arg_flag', action='store_true', help='This flag doesn\'t take an argument')
    parser.add_argument('--flag_with_default', help='This flag has a default value', default='Flag #1 default value')
    parser.add_argument('--flag_without_default', help='This flag has no default value')
    parser.add_argument('list_positional_arg', nargs='*', help='List positional arg help text')
    args = parser.parse_args()

    exit(
        main(
            args.string_positional_arg,
            args.int_positional_arg,
            args.no_arg_flag,
            args.flag_with_default,
            args.flag_without_default,
            args.list_positional_arg
        )
    )
```

## Get original markdown from reddit post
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

## Format UNIX epoch timestamp
```python
import datetime

epoch_time = 1500000000
date = datetime.datetime.utcfromtimestamp(epoch_time)

date.strftime("%b %d %Y %H:%M")
# Jul 14 2017 02:40

date.strftime("%Y%m%d%H%M%S")
# 20170714024000
```

## Scrape using Selenium WebDriver with a proxy
```python
import json
from selenium import webdriver
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.common.proxy import Proxy, ProxyType

options = webdriver.ChromeOptions()
options.add_argument('headless')
options.add_argument('window-size=1200x600')

capabilities = webdriver.DesiredCapabilities.CHROME

prox = Proxy()
prox.proxy_type = ProxyType.MANUAL
prox.http_proxy = "123.45.67.890:1234"
prox.socks_proxy = "123.45.67.890:1234"
prox.ssl_proxy = "123.45.67.890:1234"
prox.add_to_capabilities(caps)

driver = webdriver.Chrome(chrome_options=options)
driver.set_window_size(1920, 1080)
driver.maximize_window()
driver.implicitly_wait(120)

try:
    driver.get('https://api.ipify.org?format=json')
    ipJson = driver.find_element_by_css_selector('pre').text
    ip = json.loads(ipJson)['ip']
    print("WebDriver requests configured to originate from " + ip)
except Exception as e:
    print(type(e).__name__ + " Exception: " + str(e))
    traceback.print_exc()
    print("=====> Current URL:\n" + driver.current_url)
    print("=====> Page source:\n" + driver.page_source)
    print("=====> HAR log:\n" + driver.get_log("har")) # Useful! Will print out console log messages and failed requests, etc.
    driver.save_screenshot('/tmp/webdriver.png')
    driver.close()
    driver.quit()
```

## Filter csv file example
_NOTE: SHOULD PROBABLY USE PANDAS FOR THIS_  
Filter on single column:
```python
filteredLines = [line for line in open('/tmp/mp3.txt') if int(line.split(',')[0]) > 100000]
output = ''.join(filteredLines) # Already has a line break because it was never stripped
outFile = open('bigMp3.txt', 'w')
outFile.write(output)
outFile.close()
```
Filter on multiple columns:
```python
rows = [line.rstrip('\n').split(',') for line in open('/tmp/mp3.txt')]
filteredLines = [','.join(row) for row in rows if int(row[0]) > 100000 and 'foo' in row[2]]
output = '\n'.join(filteredLines)
outFile = open('bigFooMp3.txt', 'w')
outFile.write(output)
outFile.close()
```

## Filter dictionary
```python
def filterDict(dictionary, keys):
    keyValuePairs = [(key, dictionary.get(key, None)) for key in keys]
    return dict(keyValuePairs)
```

## Scrape Spotify API
### Artists
```python
#!/usr/bin/env python3

import time
import requests
import json

def pruneDict(dictionary, keys):
    keyValuePairs = [(key, dictionary.get(key, None)) for key in keys]
    return dict(keyValuePairs)

##########################################

url = "https://api.spotify.com/v1/me/following?type=artist&limit=50"

# Get auth token from website https://developer.spotify.com/console/get-following/
headers = {
    'Authorization': "Bearer AUTH_TOKEN_GOES_HERE",
    'Cache-Control': "no-cache"
}

artists = []
artistKeys = ["name", "genres", "followers", "popularity", "uri"]
count = 0

while True:
    count += 1
    response = requests.request("GET", url, headers=headers)
    responseJson = response.json()
    items = responseJson["artists"]["items"]
    artists.extend(items)

    try:
        url = responseJson["artists"]["next"]
        print(str(count) + ": " + url, flush=True)
    except Exception as err:
        print("BREAKING ON COUNT: #" + str(count) + ", " + str(err), flush=True)
        print("==========\n\n", flush=True)
        break

    time.sleep(1)

out = [pruneDict(artist, artistKeys) for artist in artists]
for artist in out:
    artist["followers"] = artist["followers"]["total"]

print(json.dumps(out))
```

## Find most profitable single trade (one buy, one sell) in stock price tick stream (with visualization)
```python
# Stock tick stream
prices = [random.randint(0,100) for x in range(100)]

best_lo, best_hi = prices[0], prices[1]
best_lo_time, best_hi_time = 0, 1
new_lo, new_hi = best_lo, best_hi
new_lo_time, new_hi_time = best_lo_time, best_hi_time
best_profit = best_hi - best_lo

for time, price in enumerate(prices):
    out = "{:3d}".format(time) + " | "
    if price > new_hi and time != 0:
        new_hi, new_hi_time = price, time
        out += "H"
    else:
        out += "."

    if price < new_lo:
        new_lo, new_lo_time = price, time
        new_hi, new_hi_time = 0, time + 1
        out += "L"
    else:
        out += "."

    new_profit = new_hi - new_lo

    if new_profit > best_profit:
        best_profit = new_profit
        best_lo, best_lo_time = new_lo, new_lo_time
        best_hi, best_hi_time = new_hi, new_hi_time
        out += "P"
    else:
        out += "."

    print(out +" " + "*" * price)

print("==========")
print("buy@${}(t{}), sell@${}(t{}), profit: ${}".format(best_lo, best_lo_time, best_hi, best_hi_time, best_profit))
```

## LRU Cache Implementation
Implements interface from https://leetcode.com/problems/lru-cache/
```python
def validated(func):
    def wrapped(*args, **kwargs):
        self = args[0]
        self.validate()
        print('🔥🔥🔥 {}{}'.format(func.__name__, args[1:]))
        result = func(*args, **kwargs)
        self.validate()
        return result

    return wrapped

class LRUCache:
    class __CacheItem:
        def __init__(self, key, value):
            self.key = key
            self.value = value
            self.next_newest_item: LRUCache.__CacheItem = None
            self.next_oldest_item: LRUCache.__CacheItem = None

        def is_oldest(self) -> bool:
            return self.next_oldest_item == None

        def is_newest(self) -> bool:
            return self.next_newest_item == None

        def __repr__(self):
            older = self.next_oldest_item.dump() if self.next_oldest_item else 'NULL'
            newer = self.next_newest_item.dump() if self.next_newest_item else 'NULL'
            return '{} < {} > {}'.format(older, self.dump(), newer)

        def dump(self):
            return '({}, {})'.format(self.key, self.value)

    def __init__(self, capacity: int):
        self.__capacity = capacity
        self.__item_count = 0
        self.__cache = {}
        self.__oldest_item: LRUCache.__CacheItem = None
        self.__newest_item: LRUCache.__CacheItem = None

    def validate(self) -> bool:
        self.__dump()

        if self.__item_count is 0: return True

        item_set = set()

        item = self.__oldest_item
        item_set.add(item)
        assert item.next_oldest_item is None
        assert item.is_oldest()

        while True:
            if item.is_newest():
                assert item.next_newest_item is None
                assert self.__newest_item is item
                break
            item.next_newest_item.next_oldest_item is item
            item = item.next_newest_item
            assert item not in item_set
            item_set.add(item)

        for item in item_set:
            assert item.key in self.__cache

        for value in self.__cache.values():
            assert value in item_set

        assert self.__item_count <= self.__capacity
        assert self.__item_count is len(item_set) is len(self.__cache)

        return True

    def __dump(self):
        print('==========')
        print('OLDEST: {}'.format(self.__oldest_item))
        print('NEWEST: {}'.format(self.__newest_item))
        print('CACHE:')
        print(self.__cache)
        print('QUEUE:')
        item = self.__oldest_item
        if item:
            while (not item.is_newest()):
                print(item)
                item = item.next_newest_item
            print(item)
        print('==========')

    @validated
    def get(self, key: int) -> int:
        if self.__capacity is 0: return -1

        if key in self.__cache:
            item = self.__cache[key]
            self.__renew_item(item)
            return item.value
        else:
            return -1

    @validated
    def put(self, key: int, value: int) -> None:
        if self.__capacity is 0: return

        if key in self.__cache:
            # Handle existing key
            item = self.__cache[key]
            item.value = value
            self.__renew_item(item)
        else:
            # Handle new key
            item = LRUCache.__CacheItem(key, value)
            self.__cache[key] = item

            if self.__item_count is 0:
                self.__oldest_item = item
                self.__newest_item = item
                self.__item_count += 1
            else:
                # Put new item at front of queue
                self.__newest_item.next_newest_item = item
                item.next_oldest_item = self.__newest_item
                self.__newest_item = item

                if not self.__capacity_reached():
                    self.__item_count += 1
                else:
                    # Eject oldest item from queue
                    self.__cache.pop(key, None)
                    self.__oldest_item = self.__oldest_item.next_newest_item
                    self.__oldest_item.next_oldest_item = None

    def __capacity_reached(self) -> bool:
        return self.__item_count >= self.__capacity

    def __renew_item(self, item: __CacheItem) -> None:
        if item.is_newest():
            return

        # Remove item from queue
        if item.is_oldest():
            self.__oldest_item = item.next_newest_item
            self.__oldest_item.next_oldest_item = None
        else:
            item.next_oldest_item.next_newest_item = item.next_newest_item
            item.next_newest_item.next_oldest_item = item.next_oldest_item

        # Put item at front of queue
        item.next_newest_item = None
        item.next_oldest_item = self.__newest_item
        self.__newest_item.next_newest_item = item
        self.__newest_item = item
```
Unit test:
```python
import unittest
from LRU_cache import *


class MyTestCase(unittest.TestCase):
    def test_something(self):
        cache = LRUCache(3)

        self.assertEqual(cache.get(11), -1)
        cache.put(11, 1)
        self.assertEqual(cache.get(11), 1)

        cache.put(22, 2)
        cache.put(22, 2)
        cache.put(22, 2)
        self.assertEqual(cache.get(11), 1)
        self.assertEqual(cache.get(22), 2)

        cache.put(11, 1)
        cache.put(11, 6)
        cache.put(11, 1)
        self.assertEqual(cache.get(11), 1)
        self.assertEqual(cache.get(22), 2)

        cache.put(11, 42)
        self.assertEqual(cache.get(11), 42)
        self.assertEqual(cache.get(22), 2)

        cache.put(33, 3)
        cache.put(33, 3)
        cache.put(33, 3)
        self.assertEqual(cache.get(11), 42)
        self.assertEqual(cache.get(22), 2)
        self.assertEqual(cache.get(33), 3)

        cache.put(44, 4)
        cache.put(44, 4)
        cache.put(44, 4)
        self.assertEqual(cache.get(11), -1)
        self.assertEqual(cache.get(22), 2)
        self.assertEqual(cache.get(33), 3)
        self.assertEqual(cache.get(44), 4)

        ##### TEST REFRESH #####

        cache.put(22, 666)
        cache.put(222, 777)
        cache.put(2222, 888)
        self.assertEqual(cache.get(44), -1)
        self.assertEqual(cache.get(22), 666)
        self.assertEqual(cache.get(222), 777)
        self.assertEqual(cache.get(2222), 888)

if __name__ == '__main__':
    unittest.main()

```