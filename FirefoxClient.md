## Methods

### connect

**connect([port], [host], callback)**

Create a remote debugging connection. Takes a port and host as optional first and second arguments, and
a callback:

```javascript
client.connect(function() {
  console.log("connection established")
});
```

#### listTabs

**listTabs(callback)

Get a list of all the currently open tabs (as `Tab` objects):

client.listTabs(function(tabs) {
  var tab = tabs[0]
  console.log("first tab:", tab.url);
})


###