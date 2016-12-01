Welcome to the Knowledge wiki!
* [Design Patterns](https://github.com/tranotheron/Knowledge/wiki/Design-Patterns)
    * [Singleton](https://github.com/tranotheron/Knowledge/wiki/Singleton)
    * [Module](https://github.com/tranotheron/Knowledge/wiki/Module)
* [Promises](https://github.com/tranotheron/Knowledge/wiki/Promises)
* [Other Related JS Topics](https://github.com/tranotheron/Knowledge/wiki/Other-related-JS-topics)

### Three ways to create objects in JavaScript:
* `var newObject = {};`
* `var newObject = Object.create(Object.prototype);`
* `var newObject = new Object();` (we can create several different object types like Array, Number, String, Object);

### Defining properties:
* `newObject.someKey = 'test';`
* `newObject['someKey'] = 'test';`
* `Object.defineProperty(newObject, "someKey", {  
    value: "test", 
    writable: true,  
    enumerable: true,  
    configurable: true   
});`
* `Object.defineProperties(newObject,
    { "someKey": {
        value: "test",
        writable: true
    }, "anotherKey": {
        value: "test2",
        writable: false
    }
});`