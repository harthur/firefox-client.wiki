## Methods

### evaluateJS

**evaluateJS(input, callback)**

Evaluate a line of JavaScript in the context of the tab's page. Callback gets object with properties `result` (a primitive or [[JSObject]]), `exception`, `exceptionMessage`.

```javascript
tab.Console.evaluateJS("6 + 7", function(err, resp) {
   if (resp.exception) {
      console.error(resp.exceptionMessage);
   }
   console.log("result of eval:", resp.result);
}
```

### startListening

**startListening(callback)**

Start listening for `"page-error"` and `"console-api-call"` events from the page.

### stopListening

**stopListening(callback)**

Stop listening for `"page-error"` and `"console-api-call"` events.

### getCachedLogs

**getCachedLogs(callback)**

Get the page errors and console logs so far for the page, including logs from before `startListening()` was called. **Note** `startListening()` must be called and completed before this.

```javascript
tab.Console.getCachedLogs(function(messages) {
  console.log(messages.length, "cached logs");
})
```

## Events

### "page-error"

Fired when there's a new error from the page. **Note**: `startListening()` must be called to receive these events.

Event object has properties  `errorMessage`, `sourceName`, `lineText`, `lineNumber`, `columnNumber`, `category`, `timeStamp`, `warning` (boolean), `error` (boolean), `exception` (boolean), `strict`, `private`.

```javascript
tab.Console.on("page-error", function(event) {
  console.log("new error:", event.errorMessage);
});
```

### "console-api-call"

Fired when a [Console API](https://developer.mozilla.org/en-US/docs/Web/API/console) call was made from JS on the page. **Note**: `startListening()` must be called to receive these events.

Event object has properties: `level`, `filename`, `lineNumber`, `functionName`, `timeStamp`, `arguments` (array of primitives or [[JSObject]]s).

```javascript
tab.Console.on("console-api-call", function(event) {
  console.log("console." + event.level, "called");
});
```