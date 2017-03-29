Terminal 1 (as a server):  
```
$ docker run --rm --volume $(pwd):/opt/demo --publish 5000:5000 --tty stharrold/demo:v0.0.1_20170329T050000Z python demo/app_api/main.py api
[...]
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger pin code: 559-860-039
172.17.0.1 - - [29/Mar/2017 05:05:41] "POST /api HTTP/1.1" 200 -
```

Terminal 2 (as a client):  
```
$ python
Python 3.6.0 |Anaconda 4.3.0 (x86_64)| (default, Dec 23 2016, 13:19:00) 
[GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> url = 'http://localhost:5000/api'
>>> import requests
>>> res = requests.post(url, '{"sl": {"0":5.7, "1":6.9}, "sw": {"0":4.4, "1":3.1}, "pl": {"0":1.5, "1":4.9}, "pw": {"0":0.4, "1":1.5}}')
>>> res.json()['results']
'{"0":{"0":0,"1":1}}'
>>> 
```