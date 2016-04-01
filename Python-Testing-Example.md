```
import socket
import ssl
import zlib

from rencode import dumps, loads

socket = ssl.wrap_socket(socket.socket(socket.AF_INET, socket.SOCK_STREAM))
socket.connect(('localhost', 58846))

req1 = ((1, 'daemon.login', ['user','password'], {}),)
zlib.compress(dumps(req1))
req1_bin = zlib.compress(dumps(req1))
"""
 results in:
[120, 156, 59, 120, 132, 177, 39, 37, 49, 53, 55, 63, 79, 47, 39, 63, 61, 51, 239, 80, 67, 67, 26, 0, 94, 105, 8, 246 ]
"""
socket.send(req1_bin)
```