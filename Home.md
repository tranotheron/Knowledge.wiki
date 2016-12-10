Welcome to the Knowledge wiki!
* [Design Patterns](https://github.com/tranotheron/Knowledge/wiki/Design-Patterns)
    * [Singleton](https://github.com/tranotheron/Knowledge/wiki/Singleton)
    * [Module](https://github.com/tranotheron/Knowledge/wiki/Module)
    * [Composite](https://github.com/tranotheron/Knowledge/wiki/Composite)
    * [Iterator](https://github.com/tranotheron/Knowledge/wiki/Iterator)
* [Promises](https://github.com/tranotheron/Knowledge/wiki/Promises)
* [Other Related JS Topics](https://github.com/tranotheron/Knowledge/wiki/Other-related-JS-topics)

### Three ways to create objects in JavaScript:
* `var newObject = {};`
* `var newObject = Object.create(Object.prototype);`
* `var newObject = new Object();` (we can create several different object types like Array, Number, String, Object);

### Defining properties:
* `newObject.someKey = 'test';`
* `newObject['someKey'] = 'test';`
* Object.defineProperty
```
Object.defineProperty(newObject, "someKey", {  
    value: "test", 
    writable: true,  
    enumerable: true,  
    configurable: true   
});
```

* Object.defineProperties
```
Object.defineProperties(newObject, {
    "someKey": {
        value: "test",
        writable: true
    },
    "anotherKey": {
        value: "test2",
        writable: false
    }
});
```

### Classes and inheritance:
* constructor 
```
function Cat() {
  this.legs = 4;
  this.sound = 'meow';
}

Cat.prototype = {
  getSound: function(){
    return this.meow;
  }
};
var c = new Cat();
```
* inheritance with the `class` keyword
```
class Polygon {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
}

class Square extends Polygon {
  constructor(sideLength) {
    super(sideLength, sideLength);
  }
  get area() {
    return this.height * this.width;
  }
  set sideLength(newLength) {
    this.height = newLength;
    this.width = newLength;
  }
}

var square = new Square(2);
```

* inheritance with cloning the prototype
```
var ClassA = function() {
    this.name = "class A";
}

ClassA.prototype.print = function() {
    console.log(this.name);
}

var ClassB = function() {
    this.name = "class B";
    this.surname = "I'm the child";
}

ClassB.prototype = Object.create(ClassA.prototype);

var b = new ClassB();

b.print();
```  

Reserved words:
```abstract,	arguments, 	boolean, 	break, 		byte, 
case,		catch, 		char, 		class*, 	const, 
continue,	debugger, 	default, 	delete, 	do, 
double,		else, 		enum*, 		eval, 		export*, 
extends*, 	false, 		final, 		finally, 	float, 
for, 		function, 	goto, 		if, 		implements, 
import*, 	in, 		instanceof, 	int, 		interface, 
let, 		long, 		native, 	new, 		null, 
package,	private, 	protected, 	public, 	return ,
short, 		static, 	super*, 	switch, 	synchronized, 
this, 		throw, 		throws, 	transient, 	true, 
try, 		typeof, 	var, 		void, 		volatile, 
while, 		with, 		yield```  
 
**Clousure**: a protected variable space, created by using nested functions  
  
JavaScript is lexically scoped, which means that functions run in the scope they are defined in, not the scope they are executed in.  
  
In JavaScript, only functions have scope; that is to say, a variable declared within a function is not accessible outside of that function.  
  
Different name for **Object Literal** is **Object Initialiser**