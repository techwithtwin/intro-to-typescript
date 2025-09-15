---
sidebar_position: 6
---

# Annotating Objects and Property Types

An object in JavaScript is a key:value pair with the key being the name and the value the value.

The value can take any valid JavaScript data type.

In this section lets look at annotating key value pairs of strings and numbers.

## Annotate an Object

In JavaScript we create a person object like this

```js
let person = {
    name: 'TechWithTwin',
    age: 20
};
```

What is the issue here?

With the above we are not able to get type completions. i.e when we write `person.name`

Also when passing this object to a function, inside the function we have no idea what the type is.

Finally annotating this object will enforce some rules that we would want. e.g the person `age` has to be a number.

```ts
let person: {
    name: string,
    age:number
} = {
    name:'TechWithTwin',
    age: 20
}
```

## Creating a type alias

A type alias is used to create types to represent primitives as well as to make the code readable

```ts
type Person = {
    name:string,
    age:number
}

let person:Person = {
    name: 'TechWithTwin',
    age:20
}

```

## Typing objects passed as arguments

To pass an object to a function we can use a type alias or write it directly

e.g.

```ts
function greetMe(person:{name:string}){}
```
or

```ts
function greetMe(person:Person){}
```

And That's it for today guys