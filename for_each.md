# for_each
The `for_each` function is used to iterate over the elements of a collection, such as a list or an array. This function allows yo specify a block of code to be executed for each element in the collection

## Implementation
In this repo, `for_each` function has implemented by two ways:
 * just simple `for_each`
 * `for_each` which can be mutating values

But both functions are must have `arr` and `callback` arguments.

### pseudo code
```python
# pseudo code for `for_each`
numbers = [...]
for x in numbers:
    print(x) # or do other things...
```
Both implementations operate with this simple logic. just loop and do something. 

that's all.

## Implementation
Both functions work like this:

functions take a reference to a vector of type `T` and applies a function
to each element in the vector. The function is passed as a parameter (`callback`)
and it must take a reference to an element of type `T`.

To ensure that the callback function has the correct signature,
this function is generic over two types: `T` and `F`.
`T` is the type of the elements in the input vector, and `F` is the type of the
callback function.

The function is also constrained by a where clause, which states that the
callback function (of type `F`) must implement the [`Fn`](https://doc.rust-lang.org/std/ops/trait.Fn.html) trait and [`FnMut`](https://doc.rust-lang.org/std/ops/trait.FnMut.html) trait, and must take
a reference to a value of type `T` as input.

This function has two parameters:
 - arr: a reference to the input vector, of type `&Vec<T>`
 - callback: the function to apply to each element, of type `F`

### `for_each`
This function, as already knows, is just simple `for_each` function. 
```rust
pub fn for_each<T, F>(arr: &Vec<T>, callback: F)
where
    F: Fn(&T),
{
    // Iterate over the elements of the given vector.
    for e in arr {
        // Call the callback function for each element.
        callback(e);
    }
}
```


### `for_each_mutable` 
```rust
pub fn for_each_mutable<T, F>(arr: &Vec<T>, mut callback: F)
where 
    F: FnMut(&T)
{
    // Iterate over the elements of the given vector.
    for e in arr {
        // Call the callback function for each element.
        // The callback function is mutable, so it can modify the element if needed.
        callback(e);
    }
}
```

## Examples

### `for_each()`
```rust
// Define a callback function that takes a reference to a string and prints it
fn print_string(s: &str) {
    println!("{}", s);
}

// Create a vector of strings
let strings = vec!["hello", "world", "how", "are", "you"];

// Apply the for_each() function to the vector, using the print_string() function as the callback
for_each(&strings, print_string);
```

In this example, the `for_each()` function applies the `print_string()` function to each element in the strings vector, and prints each string. So the output of this code would be:
```plain
hello
world
how
are
you
```
You can also use a closure as the callback function, instead of defining a separate function. Here's how you might do that:
```rust
// Create a vector of strings
let strings = vec!["hello", "world", "how", "are", "you"];

// Apply the for_each() function to the vector, using a closure as the callback
for_each(&strings, |s| println!("{}", s));
```
This code does the same thing as the previous example, but it uses a closure as the callback function instead of defining a separate function. The output would be the same.

### `for_each_mutable()`
```rust
// Define a mutable variable that will be updated by the closure
let mut sum = 0;

// Create a vector of integers
let numbers = vec![1, 2, 3, 4, 5];

// Apply the for_each_mutable() function to the vector, using a closure as the callback
for_each_mutable(&numbers, |n| {
    sum += n;
    println!("sum = {}", sum);
});
```

```plain
sum = 1
sum = 3
sum = 6
sum = 10
sum = 15
```