General Approach
---
Since version 1.4 of Wilma, it is possible to alter the message content in real-time, both the request and the response. 
Both of them can be done by using interceptors. 

Meanwhile **Request modification is always possible, the Response modification is not**. 

The reason behind this approach is that the Request is always decoded (unzipped, etc) in order to access the content, and to evaluate the stub conditions, the Response is decoded only when response alteration is planned. Decoding (unzip) and altering the Response then encoding it again (zip), always requires additional time, therefore the message flow will be slowed down a bit when the Response is altered.

To enable/disable Response modification, a new global property is introduced: `proxy.response.volatile`. When it is `false` (default), then the response cannot be changed, when it is `true`, all messages can be changed. In addition, you may specify response volatility for every message, as necessary, but only meanwhile the Request is handled by the interceptors. After that, the response volatility is decided, and cannot be changed later - so when a Response arrives - regardless if it is arriving from the Stub or from the Proxy, the response volatility is determined already. 

Available Response Volatility related functions during Request handling:
```
boolean request.isResponseVolatile() - get if the Response can or cannot be altered
void request.setResponseVolatile(boolean) - set the Response volatility
```
Available Response Volatility related functions during Response handling:
```
boolean response.isVolatile() - get if the Response can or cannot be altered
```

Modifying the Header
---
The same approach is used on both at modifying the Request and the Response:
```
public void addHeaderUpdate(final String key, final String value) - 
adds a header change request, requesting to add/alter the key with the specific value.

public void addHeaderRemove(final String key) - 
adds a header change request in order to remove the specified header, if exists
```

Modifying the Body
---
The following methods are in connection with altering the body:
```
String getBody();
setBody(String body);
setNewBody(byte[] newBody, String newBodyReadable);
```
You may use `getBody()` to get the actual body content, that will be written as body content into the log file, and 
`setBody(String body)` to set the Body content, that will be written into the log file, but this method
does NOT alter the body that will be sent back to the requestor.

The `setNewBody(byte[] newBody, String newBodyReadable)` sets the response body. The first argument will be sent as response, as it is, so must be well prepared (for example zipped, if necessary), meanwhile the second argument will be used to write the message into the log (setBody method is called).

