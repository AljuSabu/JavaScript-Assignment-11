# JavaScript Assignment 11

### 1. **Explain the scope in JavaScript.**

**Ans.** **Scope** determines **where variables, functions, and objects are accessible** in your code.

* **Global Scope** – Variables declared outside any function/block are accessible everywhere.

* **Function Scope** – Variables declared inside a function are accessible only within that function.

* **Block Scope** – Variables declared with `let` or `const` inside `{}` are limited to that block.

```js
let a = 10; // global
function test() {
  let b = 20; // function scope
  if (true) {
    let c = 30; // block scope
  }
}
```
---

### 2. **What is HOF (Higher-Order Function) ?**

**Ans.** A **Higher-Order Function** is a function that **either takes another function as an argument** or **returns a function**.

```js
function greet(name) {
  return "Hello " + name;
}

function processUser(callback) {
  console.log(callback("John"));
}

processUser(greet); // passes function as argument
```

**Examples :** `map()`, `filter()`, `reduce()` are all HOFs.

---

### 3. **What is a Callback ?**

**Ans.** A **callback** is simply a **function passed as an argument** to another function, which is **executed later**.

```js
function fetchData(callback) {
  setTimeout(() => {
    console.log("Data fetched");
    callback();
  }, 1000);
}

function showData() {
  console.log("Data displayed");
}

fetchData(showData);
```

Callbacks are often used for asynchronous operations.

---

### 4. **Explain Context in JavaScript.**

**Ans.** **Context** refers to the **value of `this`** inside a function - it determines **how a function is invoked**.

```js
const user = {
  name: "Alice",
  greet() {
    console.log(this.name);
  },
};

user.greet(); // 'this' → user → prints "Alice"
```
---

### 5. **What is Hoisting in JavaScript ?**

**Ans.** **Hoisting** means **JavaScript moves variable and function declarations to the top of their scope before execution**.

```js
console.log(x); // undefined (not error)
var x = 5;

// works because function declarations are hoisted
sayHi();
function sayHi() {
  console.log("Hi");
}
```

Variables declared with `let` and `const` are **hoisted but not initialized**, causing a **Temporal Dead Zone**.

---

### 6. **Explain Lexical Scope.**

**Ans.** **Lexical scope** means that **the scope of a variable is determined by its position in the code (at compile time)**, not by where it’s called.

```js
function outer() {
  let a = 10;
  function inner() {
    console.log(a); // can access a due to lexical scope
  }
  inner();
}
outer();
```

---

### 7. **What is Scope Chaining ?**

**Ans.** **Scope chaining** is how JavaScript **resolves variable names** — it looks up the chain of parent scopes until it finds the variable or hits the global scope.

```js
let a = 10;
function outer() {
  let b = 20;
  function inner() {
    console.log(a + b); // searches inside inner → outer → global
  }
  inner();
}
outer();
```

---

### 8. **Explain Closure.**

**Ans.** A **closure** is created when a **function remembers the variables from its lexical scope**, even after the outer function has finished executing.

```js
function outer() {
  let count = 0;
  return function inner() {
    count++;
    console.log(count);
  };
}

const counter = outer();
counter(); // 1
counter(); // 2 (still remembers count)
```

Used in data privacy, state management, and function factories.

---

### 9. **What is the difference Between `undefined` and `not defined` in JavaScript ?**

**Ans.**

* **`undefined`**

    * The variable is **declared** but **no value is assigned** to it.
    * JavaScript automatically initializes declared variables with the value `undefined`.
    * It means: “This variable exists in memory, but it doesn’t have a value yet.”
    * Example:

```js
let a;
console.log(a); // Output: undefined
```
Here, `a` is declared, but not assigned any value.

* **`not defined`**

  * The variable is **not declared at all** in the current scope.
  * Accessing it will cause a **ReferenceError**.
  * It means: “This variable doesn’t exist in memory.”
  * Example:

```js
console.log(b); // ReferenceError: b is not defined
```
Here, `b` was never declared, so JavaScript throws an error.

---

### 10. **Explane Spread and Rest Operators (`...`).**

**Ans.**

* **Spread (`...`) :** expands arrays/objects
* **Rest (`...`) :** collects multiple elements into one array or object

```js
// Spread
let arr = [1, 2, 3];
let newArr = [...arr, 4, 5]; // [1,2,3,4,5]

// Rest
function sum(...nums) {
  return nums.reduce((a, b) => a + b);
}
sum(1, 2, 3); // 6
```

---

### 11. **Explain `this` Keyword in Javascript.**

**Ans.** `this` refers to the **object that is currently executing the function**.
Its value depends on **how** the function is called, not where it’s written.

```js
const obj = {
  name: "John",
  greet() {
    console.log(this.name);
  },
};

obj.greet(); // John
```

**Arrow functions** don’t have their own `this`; they **inherit** it from their parent scope.

---