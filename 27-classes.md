
# Intro to Classes

In JavaScript, classes are associated with a prototype object by default. They are also automatically created in strict mode (`use strict`), ensuring that variables must be declared before they are used:

```js
class SomeClass {
  constructor(param1, param2) {
    this.field1 = param1;
    this.field2 = param2;
  }
}
```

To call the constructor of a class, you need to use the new keyword:

```js
const instance = new SomeClass("param1", "param2");
```

## Accessing classes

You can access an instance's prototype using the `__proto__` property, which links the object to its prototype chain:

```js
// Notice the double underscores on each side
instance.__proto__;
```

## Inheritance

JavaScript classes can inherit from other classes using the `extends` keyword. This allows a subclass to inherit properties and methods from a parent class.

To call the constructor of a parent class, use the `super()` method:

```js
super();
```

Where do we put `super`?

```js
class MyClass extends SomeClass {
  constructor(param1, param2, param3, param4) {
    // Call the parent constructor
    super(param3, param4);

    // Add new fields to prevent conflicts
    this.fieldA = param1;
    this.fieldB = param2;
  }
}
```

Example Usage:

```js
const instance = new MyClass("extra1", "extra2", "base1", "base2");

console.log(instance.field1); // "base1" (inherited from SomeClass)
console.log(instance.field2); // "base2" (inherited from SomeClass)
console.log(instance.fieldA); // "extra1" (specific to MyClass)
console.log(instance.fieldB); // "extra2" (specific to MyClass)
```

# Class Methods

## Regular Methods

These are simply functions defined inside a class:

```js
class someClass {
  constructor(param1) {
    this.field1 = param1;
    this.secretField = 3;
  }
  async doStuff() {}
  doOtherStuff() {}
}
```

These guys can be either synchronous or asynchronous.

## Getters and Setters

These guys have a bit more restrictive syntax

```js
class SomeClass {
  constructor(param1) {
    this.field1 = param1;
    this._secretField = 3;
  }
  // getter
  get secretField() {
    return this._secretField;
  }
  // setter
  set secretField(value) {
    this._secretField = value;
  }
}
```

Example usage:

```js
// init class
let theInstance = new SomeClass(3);
// set field
theInstance.secretField = 34;
// get field
console.log(theInstance.secretField);
```

# Common Class Mistakes

## Setter Naming

If you try to create the setter below, JavaScript will yell at you:

```js
set secretField(value) {
    this.secretField = value;
}
```

You’ll probably see this logged in your terminal:

```text
Maximum call stack size exceeded
```

What’s causing this? You’ve created an infinite loop because the setter keeps calling itself.

Solution? Use a different name for the internal field, such as `_secretField`, or something else completely different from the setter name. (so that the setter won’t trigger itself eternally)

## Getter Naming

Similar issues can happen with getters:

```js
get secretField() {
    return this.secretField;
}
```

In this case, you might see:

```text
Cannot set property secretField of # which has only a getter
```

How do you fix this? Similar as for the setter error solution.

## async Getting and Setting

In JavaScript, getters and setters CANNOT be `async`. This is because getters and setters are expected to be synchronous by JavaScript. SO, if you absolutely need an `async` method, make it just a regular method.

# Exercise 1 

Create a class called Character that contains:
- A name property, add a getter and a setter
- A health property, initialized to 100.
- A takeDamage(amount) method that decreases the character's health without allowing it to go below 0.
- A displayInfo() method that displays the character's name and current health in the console.

Create an instance of your class and call its displayInfo method.


# Exercise 2 
Child classes
Create two classes that extend the Character class:

Warrior
- An additional property called strength.
- An attack(target) method that decreases the target's health by the warrior's strength.
  
Wizard
- An additional property called mana, initialized to 50.
- A castSpell(target) method that inflicts 25 damage and consumes 10 mana.
- If the wizard has insufficient mana, display an appropriate message instead.
  
Both child classes must use super() in their constructors.

# Access modifiers in classes

## Vanilla JS
Before ES2022:  Developers used _ (underscore) to signal that a field/method was protected or private, but the JS engine did not enforce it!

With ES2022: # was introduced as a way to enforce the access modifiers - at runtime though (why? because JS is an interpreted language)!

```js
class BankAccount {
  owner;          // Public field
  #balance = 0;   // Private field

  constructor(owner, initialDeposit) {
    this.owner = owner;
    this.#balance = initialDeposit;
  }

  // Public method
  deposit(amount) {
    if (amount > 0) {
      this.#logTransaction(amount);
      this.#balance += amount;
    }
  }

  // Private method
  #logTransaction(amount) {
    console.log(`Deposited: $${amount}`);
  }

  getBalance() {
    return this.#balance;
  }
}
```

## TypeScript
If you use TypeScript (next semester!), the usual access modifier keywords are used: public/private/protected


## What is TypeScript?

**JavaScript, but with types!**

- TypeScript (TS) is a superset of JavaScript (JS).
- Everything you learned this semester still applies.
- TypeScript introduces static type checking.
- Errors can be detected before running your program.
- TypeScript is converted into JavaScript, which runs in the browser.

**TypeScript (.ts) → Compiler → JavaScript (.js)**

**Catch mistakes before they become bugs.**

#### JavaScript

```javascript
function add(a, b) {
    return a + b;
}

add(5, "10"); // Returns "510" — unexpected!
```

#### TypeScript

```typescript
function add(a: number, b: number) {
    return a + b;
}

add(5, "10"); // Type error detected!
```

#### Benefits

- Earlier error detection
- Better autocomplete in VS Code
- Easier to understand and maintain code
- Greater confidence when working on large projects




