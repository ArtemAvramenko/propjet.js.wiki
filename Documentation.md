# Background
propjet.js provides fluent interface for declaring reactive properties.

# Conventions
* `T` – type of property value
* `TPromise` – type of promise that returns a value. Can be any type with `then` method:
  * [ES6 Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)
  * [JQueryPromise](https://api.jquery.com/promise/)
  * [angular.IPromise](https://docs.angularjs.org/api/ng/service/$q#the-promise-api)
  * [Q.IPromise](http://documentup.com/kriskowal/q/)
  * [RSVP.Promise](https://github.com/tildeio/rsvp.js/)
  * [other Promises/A+ implementation](https://promisesaplus.com/implementations)

# Functions
```ShellSession
propjet<T>()
propjet<T>(object, propertyName)
```
Starts a property declaration.

---
```ShellSession
from<TPromise>()
```
Specifies that property is deferred. 

---
```ShellSession
require(...() => any)
```
Specifies data sources.

---
```ShellSession
default(() => T)
```
Specifies a default value.
Called when no value is set yet or some requirement is changed.
It not used for regular properties with getter.

---
```ShellSession
get((...sourceValues) => T)
get((...sourceValues) => TPromise)
```
Specifies a getter.

---
```ShellSession
with((newValue, oldValue) => T)
```
Specifies a filter. Called after getter and before setter.

---
```ShellSession
set(newValue => void)
set((newValue, ...sourceValues) => TPromise)
```
Specifies a setter.

---
```ShellSession
declare(isFunction)
```
Declares a property or creates a getter/setter function.

---