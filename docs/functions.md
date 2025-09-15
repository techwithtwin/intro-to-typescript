---
sidebar_position: 4
---

# Functions & Their Return types

Let's Create functions and see how we can add type annotations to function arguments and their return types.

Example:
```js
function add(a,b){
    return a + b
}
```
In the above function how would we know what should be passed as **a or b**? 😂😂😂😂

I hope you can see why we need typescript because this is very dangerous

## Argument type annotations

Argument annotation is based on what type of value is to be passed.

In TypeScript we can pass any valid JavaScript data type so, annotation depends on what is bing passed.

### Annotating variables.

To annotate a variable you use this syntax `variableName: type` 

e.g,
```js
function greetMe(name:string){
    console.log(name);
}

greetMe("TechWithTwin");
```

In the above we specify that name should be a string.

:::tip

We will see how we can annotate different types of data when we get there e.g objects, arrays, functions e.t.c
:::

### Annotating return types

The most usecase of a function is to do some action and return some values back to us.

For instance

```js
function add(a:number,b:number){
    return a+b
}
```
In the above function we don't know what will be returned and there is no way of enforcing it.

To annotate a function's return type we use this syntax `function example():number{}`

```ts
function add(a:number,b:number):number{}
```

:::tip
A function that does not return anything should be annotated by `void`
:::

Next let's look at Object annotations. 😊