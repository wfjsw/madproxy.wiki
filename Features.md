madproxy now supports 3 features: `CONNECT`, `WebSocket` and `Common`.   
Choose the feature you want in `config.json`. Multiple choices are allowed.  
Key: `"enabled_feature"`  
Default Value: `["connect", "websocket", "common"]`

## `CONNECT`

madproxy supports connection template as following:
```
CONNECT [host_port] HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
```
The proxy will send a response like below:
```
HTTP/1.1 200 OK

```
And your tunnel to [host_port] is ready.

Note that you are able to specify target not only in CONNECT request but also in one of the header below, or even more, hardcode.  
See Target Selection for more details.

## Websocket

madproxy supports connection template as following:
```
POST [host_port] HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
Upgrade: WebSocket
Connection: Upgrade
```
Note 1: You can replace POST with whatever vaild Method.
Note 2: `Upgrade: WebSocket`,`Connection: Upgrade` is a must here to trigger 'upgrade' listener.

The proxy will send a response like below:
```
HTTP/1.1 101 Web Socket Protocol Handshake
Upgrade: WebSocket
Connection: Upgrade

```
And your tunnel to [host_port] is ready.

Target Selection rule is same as CONNECT.

## Common Request

madproxy supports connection template as following:
```
POST [host_port] HTTP/1.1
Host: whatever.you.want.there.is.nothing.serious.with.here
X-Whatever-Header-You-Want: And Whatever Value
```
Things are same as websocket here without `Upgrade` headers.  
You can still replace POST with whatever vaild Method.

The proxy will send a response like below:
```
HTTP/1.1 200 OK

```
And your tunnel to [host_port] is ready.

Target Selection rule is same as CONNECT.