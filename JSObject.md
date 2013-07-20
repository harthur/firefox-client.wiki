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
obj.ownPropertyNames(function(err, names) {
  console.log("first own property:", names[0]);
})
```

### ownPropertyDescriptor

**ownPropertyDescriptor(name, callback)**

See [Object.getOwnPropertyDescriptor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyDescriptor?redirectlocale=en-US&redirectslug=JavaScript%2FReference%2FGlobal_Objects%2FObject%2FgetOwnPropertyDescriptor). Callback gets an object with properties: `configurable` (boolean), `writable` (boolean), `enumerable` (boolean), and `value` (a primitive or [[JSObject]]).

```javascript
obj.ownPropertyDescriptor('foo', function(err, descriptor) {
  console.log("foo has value", descriptor.value);
})
```

### ownProperties

**ownProperties(callback)**

Get all the properties of the object and not its prototype. Callback gets an object keyed on property name with property descriptor objects as values.

```javascript
obj.ownProperties(function(err, properties) {
  for (name in properties) {
    console.log(name + ": " + properties[name].value);
  }
})
```

#### prototype

**prototype(callback)**

Get the prototype object of this object. See [Object.prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype?redirectlocale=en-US&redirectslug=JavaScript%2FReference%2FGlobal_Objects%2FObject%2Fprototype). Callback gets the prototype as a [[JSObject]]

```javascript
obj.prototype(function(err, prototype) {
  prototype.ownPropertyNames(function(err, names) {
    console.log("prototype properties:", names);
  })
})
```
