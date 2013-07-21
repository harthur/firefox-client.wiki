Events: "update"

## Properties

### url

URL of the request.

### method

HTTP method of the request, e.g. `"GET"`

### isXHR

Whether the request is an XHR request.

## Methods

### getRequestHeaders

**getRequestHeaders(cb)**

**getRequestCookies(cb)**

**getRequestPostData(cb)**

**getResponseHeaders(cb)**

**getResponseCookies(cb)**

**getResponseContent(cb)**

**getEventTimings(cb)**

## Events

### request-headers

Fired when request headers are available. Event properties: `headers` (count of headers), `headersSize` (bytes).

### request-cookies

Fired when the request cookies are available. Event properties: `cookies` (count of cookies).

### request-postdata

Fired when the request POST data is available. Event properties: `dataSize` (length of data), `discardRequestBody` (if the data was not recorded).

### response-start

Fired when initial response information is available. Event properties `response`.

### response-headers

Fired when the response headers are available. Event properties: `headers` (number of headers), `headerSize` (size in bytes).

### response-cookies

Fired when response cookies are available. Event properties: `cookies` (number of cookies).

### response-content

Fired when response body is available. Event properties: `mimeType`, `contentSize` (bytes), `discardResponseBody`

### event-timings

Fired when event timing info is available. Event properties: `totalTime` (total time of event in ms).
