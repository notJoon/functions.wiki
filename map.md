# map

The `map` function allows to apply a function to every element in an iterable. it takes two argument:
 1. The iterable that you want to apply the function to. (`arr`)
 2. The function that you want to apply (`callback`)

## Implementation
```rust
// This `map` function returns a vector of the results, of type Vec<U>
pub fn map<F, T, U>(arr: Vec<T>, callback: F) -> Vec<U> 
where 
    F: Fn(T) -> U
{   
    // First, create a new vector to hold the results(`mapped).
    // The capacity of the vector is set to the length of the input vector,
    // so we can avoid reallocating memory as we add elements to the vector.
    // but you can just use `Vec::new()` too.
    let capacity = arr.len();
    let mut mapped = Vec::with_capacity(capacity);

    // Next, iterate over the elements in the input vector.
    // For each element, apply the callback function and add the result
    // to the end of the result vector.
    for e in arr {
        mapped.push(callback(e));
    }

    // Finally, return the result vector
    mapped
}
```

This function takes a vector of type `T`, applies a function to each element,
and returns a new vector of the results.

The function is passed as a parameter (`callback`), and it must take an
element of type `T` and return a value of type `U`.

To ensure that the callback function has the correct signature,
this function is generic over three types: `F`, `T`, and `U`.
`F` is the type of the callback function, `T` is the type of the elements
in the input vector, and `U` is the type of the elements in the output vector.

The function is also constrained by a where clause, which states that the
callback function (of type `F`) must implement the `Fn` trait, and must take
a value of type `T` as input and return a value of type `U`.

This function has two parameters:
 - `arr`: the input vector, of type `Vec<T>`
 - `callback`: the function to apply to each element, of type `F`

## How to use this?
To use this function, you must need to define a `callback` function that takes an element of the correct type and returns avalue of the correcxt type.

Then you would call the `map()` function, passing it your input vector and call `callback` function as arguments.

### Examples
```rust
// Define a callback function that takes a string and returns its length
fn string_length(s: &str) -> usize {
    s.len()
}

// Create a vector of strings
let strings = vec!["hello", "world", "how", "are", "you"];

// Apply the map() function to the vector, using the string_length() function as the callback
let lengths = map(strings, string_length);

// Print the result
println!("{:?}", lengths);
```
In this example, the `map()` function applies the `string_length()` function to each element in the strings vector, and returns a new vector containing the lengths of each string. So the output of this code would be `[5, 5, 3, 3, 3]`.

You can also use a `closure` as the callback function, instead of defining a separate function. Here's how you might do that:
```rust
// Create a vector of strings
let strings = vec!["hello", "world", "how", "are", "you"];

// Apply the map() function to the vector, using a closure as the callback
let lengths = map(strings, |s| s.len());

// Print the result
println!("{:?}", lengths);
```
This code does the same thing as the previous example, but it uses a closure as the callback function instead of defining a separate function. 

The output would be the same: `[5, 5, 3, 3, 3]`.