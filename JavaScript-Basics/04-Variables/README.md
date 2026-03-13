# Variable

## A variable

A variable is a “named storage” for data. We can use variables to store goodies, visitors, and other data.
To create a variable in JavaScript, use the `let` keyword.


- The statement below creates (in other words: declares) a variable with the name `“message”`:

```js
let message;
```

- Now, we can put some data into it by using the assignment operator `=`:

```js
let message;

message = 'Hello'; // store the string 'Hello' in the variable named message
```

- The string is now saved into the memory area associated with the variable. We can access it using the variable name:

```js
let message;
message = 'Hello!';

alert(message); // shows the variable content
```

- To be concise, we can combine the variable declaration and assignment into a single line:

```js
let message = 'Hello!'; // define the variable and assign the value

alert(message); // Hello!
```

- We can also declare multiple variables in one line:

```js
let user = 'John', age = 25, message = 'Hello';
```

That might seem shorter, but we don’t recommend it. For the sake of better readability, please use a single line per variable.

- The multiline variant is a bit longer, but easier to read:

```js
let user = 'John';
let age = 25;
let message = 'Hello';
```

- Some people also define multiple variables in this multiline style:

```js
let user = 'John',
  age = 25,
  message = 'Hello';
  ```

- …Or even in the “comma-first” style:

```js
let user = 'John'
  , age = 25
  , message = 'Hello';
  ```

Technically, all these variants do the same thing. So, it’s a matter of personal taste and aesthetics.


## `var` instead of `let`

In older scripts, you may also find another keyword: `var` instead of let:

```js
var message = 'Hello';
```

The `var` keyword is almost the same as `let`. It also declares a variable but in a slightly different, “old-school” way.
There are subtle differences between `let` and `var`, but they do not matter to us yet. We’ll cover them in detail in the chapter The old `"var"`.


## A real-life analogy

We can easily grasp the concept of a “variable” if we imagine it as a “box” for data, with a uniquely-named sticker on it.

- For instance, the variable message can be imagined as a box labelled "message" with the value "Hello!" in it:
We can put any value in the box.

We can also change it as many times as we want:

```js
let message;

message = 'Hello!';

message = 'World!'; // value changed

alert(message);
```

- When the value is changed, the old data is removed from the variable:

We can also declare two variables and copy data from one into the other.

```js
let hello = 'Hello world!';

let message;

// copy 'Hello world' from hello into message
message = hello;

// now two variables hold the same data
alert(hello); // Hello world!
alert(message); // Hello world!
```

## Declaring twice triggers an error

A variable should be declared only once.

A repeated declaration of the same variable is an error:

```js
let message = "This";

// repeated 'let' leads to an error
let message = "That"; // SyntaxError: 'message' has already been declared
```

So, we should declare a variable once and then refer to it without let.


## Variable naming

There are two limitations on variable names in JavaScript:

### Aturan Penamaan Variabel

1. Harus dengan huruf, `(_)` atau `($)`.
2. Tidak boleh mulai dengan angka.
3. Case sensitive ((age) beda dengan (Age)). age: variabel pertama, Age: variabel kedua.
4. Gunakan `camelCase` (kata pertama huruf kecil, lalu setiap kata berikutnya diawali huruf besar tanpa spasi atau tanda pemisah).

```js
// valid
let studentName;
let _Score;
let $total;

// invalid
let 1stPlace;
```

- Examples of valid names:

```js
let userName;
let test123;
```


- These names are valid:

```js
let $ = 1; // declared a variable with the name "$"
let _ = 2; // and now a variable with the name "_"

alert($ + _); // 3
```

- Examples of incorrect variable names:

```js
let 1a; // cannot start with a digit

let my-name; // hyphens '-' aren't allowed in the name
```

## Case matters

Variables named apple and APPLE are two different variables.
Non-Latin letters are allowed, but not recommended

It is possible to use any language, including Cyrillic letters, Chinese logograms and so on, like this:

```js
let имя = '...';
let 我 = '...';
```

Technically, there is no error here. Such names are allowed, but there is an international convention to use English in variable names. Even if we’re writing a small script, it may have a long life ahead. People from other countries may need to read it sometime.


## Reserved names

There is a list of reserved words, which cannot be used as variable names because they are used by the language itself.
For example: `let`, `class`, `return`, and `function` are reserved.

The code below gives a syntax error:

```js
let let = 5; // can't name a variable "let", error!
let return = 5; // also can't name it "return", error!
```

## An assignment without use strict

Normally, we need to define a variable before using it. But in the old times, it was technically possible to create a variable by a mere assignment of the value without using let. This still works now if we don’t put use strict in our scripts to maintain compatibility with old scripts.

```js
// note: no "use strict" in this example

num = 5; // the variable "num" is created if it didn't exist

alert(num); // 5
```

- This is a bad practice and would cause an error in strict mode:

```js
"use strict";

num = 5; // error: num is not defined
```

## Constants

To declare a constant (unchanging) variable, use const instead of let:

```js
const myBirthday = '18.04.1982';
```

Variables declared using const are called “constants”. They cannot be reassigned. An attempt to do so would cause an error:

```js
const myBirthday = '18.04.1982';

myBirthday = '01.01.2001'; // error, can't reassign the constant!
```

When a programmer is sure that a variable will never change, they can declare it with const to guarantee and communicate that fact to everyone.


## Summary

We can declare variables to store data by using the var, let, or const keywords.

- `let` – is a modern variable declaration.

- `var` – is an old-school variable declaration. Normally we don’t use it at all, but we’ll cover subtle differences from `let` in the chapter The old "var", just in case you need them.

- `const` – is like let, but the value of the variable can’t be changed.
