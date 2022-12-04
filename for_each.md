# for_each
The `for_each` function is used to iterate over the elements of a collection, such as a list or an array. This function allows yo specify a block of code to be executed for each element in the collection

## Implementation
In this repo, `for_each` function has implemented by two different ways:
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
