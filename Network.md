## Methods

### sendHTTPRequest

**sendHTTPRequest(options, cb)**

Send an XHR request from the page. Callback gets a [[NetworkEvent]].

```javascript
var request = {
  url: "test.com",
  method: "GET",
  headers: [{name: "test-header", value: "test-value"}]
};

tab.Network.sendHTTPRequest(request, function(err, netEvent) {
  console.log("sending XHR request");
});
```

### startLogging

**startLogging(cb)**

Start logging network request from the page.

### stopLogging

**stopLogging(cb)**

Stop logging network requests on the page. Call this when you don't need to monitor requests anymore.

## Events

### network-event

Fired when a new network request has been made from the page. **Note**: `startLogging()` must be called to receive these events.

Event object is a [[NetworkEvent]].

```javascript
tab.Network.on("network-event", function(netEvent) {
  console.log("new request:", netEvent.method, netEvent.url);
});
```