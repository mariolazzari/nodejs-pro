# NodeJS Pro: Advanced Streams, Design Patterns, Performance

## Design patterns: creational

### Singleton

Creational design pattern that ensures a class has only one instance and provides a global point of access

```js
class Logger {
  constructor() {
    this.logs = [];
  }

  get count() {
    return this.logs.length;
  }

  log(message) {
    const timestamp = new Date().toISOString();
    this.logs.push({ message, timestamp });
    console.log(`${timestamp} - ${message}`);
  }
}

class Singleton {
  constructor() {
    if (!Singleton.instance) {
      Singleton.instance = new Logger();
    }
  }

  getInstance() {
    return Singleton.instance;
  }
}

module.exports = Singleton;
```

### Singleton simpler version

```js
class Logger {
  constructor() {
    this.logs = [];
  }

  get count() {
    return this.logs.length;
  }

  log(message) {
    const timestamp = new Date().toISOString();
    this.logs.push({ message, timestamp });
    console.log(`${timestamp} - ${message}`);
  }
}

module.exports = new Logger();
```

### Singleton considerations

- share state
- avoid expensive object creations
- sync access

### Prototype

Creational design pattern used to create new objects by copying (cloning) an existing object, called the prototype, instead of creating new ones

```js
class Customer {
  constructor(name = "no name") {
    this._name = name;
    this._cartItems = [];
  }

  set name(value) {
    this._name = value;
  }

  get name() {
    return this._name;
  }

  get cartItems() {
    return this._cartItems.join(", ");
  }

  addItemToList(item) {
    this._cartItems.push(item);
  }

  clone() {
    var proto = Object.getPrototypeOf(this);
    var cloned = Object.create(proto);

    cloned._name = this._name;
    cloned._cartItems = [...this._cartItems];

    return cloned;
  }
}

module.exports = Customer;
```

### Factory pattern

Creational design pattern used to create objects without exposing the instantiation logic

```js
const Employee = require("./Employee");
const Customer = require("./Customer");

const personFactory = (name, funds = 0, type, employer) => {
  if (type === "employee") {
    return new Employee(name, funds, employer);
  }
  return new Customer(name, funds);
};
```
