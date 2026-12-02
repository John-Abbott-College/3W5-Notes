



# Quick Recap

## .then() vs Callbacks

```js
// callback hell
call1(function (result1, error1) {
  if (error1) {
    //handle error
  }
  call2(result1, function (result2, error2) {
    if (error2) {
      //handle error
    }
    call3(result2, function (result3, error2) {
      if (error3) {
        //handle error
      }
      // do something with result3
    });
  });
});
```

In the above code, each function (`call1`, `call2`, and `call3`) depends on the result of the _previous function_, leading to deeply nested callbacks. In callback hell, Error handling becomes repetitive and scattered.

We can fix this with `Promise`s comme ca:

```js
// Traditional Promises
call1()
  .then((result1) => call2(result1))
  .then((result2) => call3(result2))
  .then((result3) => {
    // Do something with result3
  })
  .catch((error) => {
    // Handle errors in one place 
  });
```

Promises are preferred to callback hell because:

- Clarity in execution
- Simplicity in error handling

# Async / Await

Alright, so we know that `Promises` made handling asynchronous code a lot easier than the old "callback hell" approach. But when you start chaining too many promises, the code can still get messy and hard on our eyes

## Where does Async Await come in?

`async` and `await` make your code look cuter and easier to follow by letting you write asynchronous code in a more natural way, almost like regular synchronous code (but not quite)

- `async` 👉 A keyword used to declare a function that will handle asynchronous actions

- `await` 👉 A keyword used to pause the function until a promise is `resolve`d or `reject`ed

  

## An example

The `teacherMustGrade` function is an `async` function:

```js
// Declare the function with "async"
async function teacherMustGrade(assignment) {
  const deadline = new Date("2026-11-03");

  // TODO - Simulate a wait period of 3 seconds instead of 3 days

  const today = new Date();
  if (today <= deadline) {
    return { grade: 0.8, comments: ["blah", "blah"] };
  } else {
    throw new Error(
      `Teacher slept through her deadline and failed to grade your ${assignment.name}`
    );
  }
}
```

The `teacherMustGrade` function is marked as `async`, meaning we’ll need to `await` its result when we call it, like this:

```js
try {
  // "await" the response
  const feedback = await teachereMustGrade({
    name: "Assignment 2",
    content: "some really cool code",
  });
  // synchronous code can now be executed
  const response = checkGrade(feedback);
  sendTeacherDM(response);
} catch (error) {
  console.log(error.message);
}
```

With `try` and `catch`,  you can wrap everything in one simple block.

## Can we have awaits inside of async functions?

Yes 👉 If we need to simulate a delay inside `teacherMustGrade`, we can use `await` as follows:

```js
// Simulate a wait period of 3 seconds instead of 3 days
await new Promise((resolve) => setTimeout(resolve, 3000));
```

💡 Note: Once you have an `await` in a function, the function itself **must** be marked `async`.

# Exercise 1

Use `async` and `await`



Run this code and see how the messages are logged:

```javascript
async function myFunction()
{
    console.log('In the function!');
    const result = await one();

    console.log(result)}
}

console.log("Before");
myFunction();
console.log("After");
```

## Modern Promises

To further simplify, you could use `async`/`await`:

```js
// modern syntax
async function main() {
  try {
    const result1 = await call1();
    const result2 = await call2(result);
    const result3 = await call3(result2);
    // Do something with result3
  } catch (error) {
    // Handle errors
  }
}
```

Why do we love modern promises?

- The code reads like synchronous code
- You can share `result`s across multiple steps

## Promise.all

In the above examples, you need to `await` for one step to resolve before resolving the next step. However let's say their `result`s are _independent_ from each other. Then we can use `Promise.all()` to resolve things all at once:

```js
// Promise Everything
async function main() {
  try {
    const [result1, result2, result3] = await Promise.all([
      call1(),
      call2(),
      call3(),
    ]);
    // Do something with results
  } catch (error) {
    // Handle errors
  }
}
```

This allows their execution to run _concurrently_.

## Common Mistakes

- Putting an `await` statement at the "top level" instead of wrapping it in a `main` function
- `Promise.all` requires an array of promises
- Not `await`ing for ALL your promises to resolve (untracked promises are stinky)

# Flow of Execution

Using `async`/ `await` creates asynchronous code that looks "synchronous"

## Concrete Example

When does what print?

```js
let myPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("hi");
    console.log("C");
  }, 5000);
});
async function test() {
  // return new Promise( (resolve, reject) => {
  let result = await myPromise;
  console.log(result);
  //}
}

console.log("A");
let testReturn = test();
console.log("B");
```

You should see the following printed to the terminal:

```text
A
B
C
hi
```

## Why?

- Step 1) Console logs are "synchronous" so `console.log("A")` runs first
- Step ??) `let testReturn = test()` is `async` because it has an `await` so that returns a "pending promise"
- Step 2) `console.log("B")` the previous step returned a pending Promise that didn’t block the "main" thread, so we print `"B"` right after `"A"`
- Step ??) `myPromise`'s `setTimeout` begins counting down 5 seconds
- Step 3) `"C"` prints after 5 seconds.
- Step 4) Finally, `"hi"` prints after `C`, when `await myPromise` resolves.

# Mini Quiz

What is `Jimmy` assigned to?

```js
async function test() {
  return "cheese";
}
let jimmy = test();
```

Jimmy will ALSO result in a:

```text
promise
```

Why? `test()` is an `async` function, so it ALWAYS returns a `promise`



# Page blocking

To block or not to block, that is the question. Given the below sleep function:

```js
function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}
```

## Q1

```js
async function test() {
  await sleep(10000);
  console.log("hi");
}
test();
```

Will it block? YES

Why? `sleep(10000)` pauses for 10 seconds.

## Q2

```js
function test() {
  return new Promise((resolve, reject) => {
    sleep(10000);
    resolve(6);
  });
}
test();
console.log("hi");
```

Will it block? NOPE

Why? Even though `sleep(10000)` pauses within the `Promise`, it doesn’t stop `console.log("hi")` from running _immediately_ afterward

## Q3

```js
async function test() {
  await sleep(10000);
  return 6;
}
test();
console.log("hi");
```

Will it block? NOPE

Why? Since `test()` is declared as an `async` function, it ALWAYS returns a `promise` allowing JavaScript to skip over the internal `sleep(10000)`
