madproxy supports 3 ways of selecting target.

Key: `"target"`  
Default Value: `"header:x-connect-to"`

Target always have a format of `host:port`.

## `default`

madproxy will pick out target from request first line.
"target" => `"default"`

Example: (Assume the real target is `192.168.1.1:80`)  
1.
```
CONNECT 192.168.1.1:80 HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
```

2.
```
POST 192.168.1.1:80 HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
Upgrade: WebSocket
Connection: Upgrade
```

3.
```
POST 192.168.1.1:80 HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
```

## `header`

madproxy will pick out target from a specified header in request.  
"target" => `"header:your-arbitrary-header"`  
The header name is case-insensitive.


Example: (when `"target": "header:x-connect-to"` and the real target is `192.168.1.1:80`)  
1.
```
CONNECT www.baidu.com:443 HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
X-Connect-To: 192.168.1.1:80
```

2.
```
POST www.baidu.com:443 HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
X-Connect-To: 192.168.1.1:80
Upgrade: WebSocket
Connection: Upgrade
```

3.
```
POST www.baidu.com:443 HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
X-Connect-To: 192.168.1.1:80
```

## `url`(hardcode)

You can hardcode a target at config. No matter what your request says, the tunnel will always open between you and your hardcoded server.

Example config: "target" => `"url:192.168.1.1:80"` (don't forget the `,`)