# Background
propjet.js provides fluent interface for declaring reactive properties.

# Conventions:
* `T`- type of property value
* `TPromise` - type of promise that returns a value. Can be any type with `then` method:
  * [ES6 Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)
  * [JQueryPromise](https://api.jquery.com/promise/)
  * [angular.IPromise](https://docs.angularjs.org/api/ng/service/$q#the-promise-api)
  * [Q.IPromise](http://documentup.com/kriskowal/q/)
  * [RSVP.Promise](https://github.com/tildeio/rsvp.js/)
  * [other Promises/A+ implementation](https://promisesaplus.com/implementations)


# Functions:
```Stylus
propjet<T>()
propjet<T>(object, propertyName)
```
  Starts a property declaration.

___
```Stylus
from<TPromise>()
```
Specifies that property is deferred. 

___
```Stylus
require(...() => any)
```
Specifies data sources.

___
```Stylus
default(() => T)
```
Specifies a default value.
Called when no value is set yet or some requirement is changed.
It not used for regular properties with getter.

___
```Stylus
get((...sourceValues) => T)
get((...sourceValues) => TPromise)
```
Specifies a getter

___
```Stylus
with((newValue, oldValue) => T)
```
Specifies a filter. Called after getter and before setter.

___
```Stylus
set(newValue => void)
set((newValue, ...sourceValues) => TPromise)
```
Specifies a setter.

___
```Stylus
declare(isFunction)
```
Declares a property or creates a getter/setter function.