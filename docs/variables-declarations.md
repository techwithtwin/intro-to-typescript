---
sidebar_position: 3
---

# Variable Declarations

Let's look at how variables are declared and how typescript helps us avoid unnecessary mistakes

## Age variable

```js
let age = 20; //! inference

age = "school"; // type-checking
```

In the above example declaring a variable without specifying the type, makes typescript to **infer** the type.

On the next line trying to re-assign the variable with a string throws an error. This is because typescript is **type-checking**

:::note

Once a variable is created and the type is infered, there is no way to change the type from that point.

:::

## Using const

Take an example of

```js
const score = 80; // Literal type
```

In the above example the type of score is not type number but **type 80**

This is also known as a **literal type** - which means we are creating a value but the type of value is the value itself.

## Type Casting using as "I know better"

This means specifying the type to be used in place of another e.g

```js
let height = 40 as const;

```

In the above example we are using the as keyword to specify the type to be used. Now height behaves like a constant.

## Variables Declaration before initialization

Variables declared without a value get the **any** type.

```js
let lastLogin; // any

lastLogin = new Date();
// last login does not take the date type but retains the any type

lastLogin = 0;
// this should essentially not work but it works now so lets fix this
```

How can we fix this by adding a type annotation.

Type annotation is basically telling typescript the expected type of the variable ahead of time.

```js
let lastLogin: Date;

lastLogin = 0; // we get an errror here
```

Next, lets look at Functions & their Return types
