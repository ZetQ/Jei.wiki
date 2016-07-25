# `jei.Base`
This class is the base for all types included in Jei. To make Jei work correctly, every class should extend from this one.

## What does it do?
The `Base`-Class consists of multiple static methods, which act as pseudo-global functions.
These functions shorten Java-code immensely, and make it more fun.

## Documentation

| Name                                             | Modifiers          | Description                            |
|:-------------------------------------------------|:------------------ |:---------------------------------------|
| `__<A, B>(a: A, b: B): Tuple2<A, B>`             | `protected static` | Shorthand for `new Tuple2<>(a, b);`    |
| `__<A, B, C>(a: A, b: B, c: C): Tuple3<A, B, C>` | `protected static` | Shorthand for `new Tuple3<>(a, b, c);` |
| `array<T>(values: T...): Array<T>`               | `protected static` | Shorthand for `Array.of(values);`      |
| `call<T>(consumer: Consumer<T>, argument: T)`: void | `protected static` | Equal to `consumer.invoke(argument)`. Meant to be used with a new lambda, e.g.: `call(arg -> print(arg), "Hello, World!");` 

#### `array<T>(values: T...)`: `Array<T>`
<table><tr><td>protected</td><td>static</td></tr></table>
Shorthand for `Array.of(values);`.

#### `call<T>(consumer: Consumer<T>, argument: T)`: `void`
<table><tr><td>protected</td><td>static</td></tr></table>
  
