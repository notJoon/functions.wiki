## Filter
`filter` function is a common [higher-order function(HOF)](https://github.com/notJoon/functions/wiki/Higher-Order-Function) that is used to select certain elements from a list or array based on given criteria. 

This function takes 2 arguments: 
 1. a function that specifies the criteria
 2. the list or array ([collections](https://doc.rust-lang.org/std/collections/index.html)) to be filtered

The `filter` function then returns a new list or array thay contains only the elements from the original list that satisfy the given criteria.

## Implementation
```rust
// This is a generic function that filters a given list or array using a callback function.
// The callback function specifies the criteria for selecting elements from the original list,
// and the `filter()` function returns a new list containing only the elements that satisfy
// the given criteria.
pub fn filter<F, T, U>(arr: Vec<T>, callback: F) -> Vec<U> 
where 
    // The callback function, `F`, must implement the `Fn` trait and take an element of
    // type `T` from the original list as its argument. It must return an `Option` value
    // of type `U`, which is the type of the resulting list.
    F: Fn(T) -> Option<U>
{
    // Create an empty vector to store the resulting list.
    let mut filtered = Vec::new(); 

    // Loop through each element in the original list.
    for e in arr {
        // If the callback function returns a `Some` value when applied to the current
        // element, add that value to the resulting list.
        if let Some(mapped) = callback(e) {
            filtered.push(mapped);
        }
    }

    // Return the resulting list.
    filtered
}

```

 This code uses generics to make the `filter()` function flexible and reusable. The `F`, `T`, and `U` type parameters represent the types of the callback function, the elements in the original list, and the elements in the resulting list, respectively. 

 The function is also constrained by the [`Fn`](https://doc.rust-lang.org/std/ops/trait.Fn.html#) trait, which ensures that the callback function has the correct signature (takes an element of type `T` and returns an Option value of type `U`). The function then uses a for loop to iterate over the elements in the original list, applying the callback function to each element and adding the resulting values to a new list. Finally, the function returns the resulting list.

## Example
One possible use case for this function is to filter a list of numbers to only include even numbers. This can be done by passing a callback function that takes a number as its argument and returns Some if the number is even, and None otherwise. For example:

```rust
let numbers = vec![1, 2, 3, 4, 5, 6];

// Define a callback function that checks if a number is even.
let is_even = |x| if x % 2 == 0 { Some(x) } else { None };

// Use the `filter` function to only include even numbers in the resulting list.
let even_numbers = filter(numbers, is_even);

// The resulting list should be [2, 4, 6].
```


---

## Reference
* MDN [`Array.prototype.filter()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)