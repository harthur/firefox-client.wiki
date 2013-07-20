## Properties

### class

The class of the object. Functions have class `"Function"`

### name

The `name` of the function.

### displayName

The `displayName` of the function, if that property was set on the object.

## Methods

### ownPropertyNames

**ownPropertyNames(callback)**

See [Object.getOwnPropertyNames](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames)

```javascript
obj.ownPropertyNames(function(names) {
  console.log("first own property:", names[0]);
})
```

### ownPropertyDescriptor

**ownPropertyDescriptor(name, callback)**

See [Object.getOwnPropertyDescriptor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyDescriptor?redirectlocale=en-US&redirectslug=JavaScript%2FReference%2FGlobal_Objects%2FObject%2FgetOwnPropertyDescriptor). Callback is called with an object with properties: `configurable` (boolean), `writable` (boolean), `enumerable` (boolean), and `value` (a primitive or [[JSObject]]).

```javascript
obj.ownPropertyDescriptor('foo', function(descriptor) {
  console.log("foo has value", descriptor.value);
})
```

, ownProperties(), prototype()

### connect

**connect([port], [host], callback)**

Create a remote debugging connection. Port defaults to `6000` and host defaults to `localhost`.

```javascript
client.connect(function(err) {
  console.log("connection established")
});
```