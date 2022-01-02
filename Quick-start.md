This page contains a short guide on how to quickly start using the OpString library for most use cases.

For a complete overview of what you can do, check the [overview](https://github.com/Lut99/opstring/wiki/Overview) page.

## Non-muteable access
The OpString library is build around the OpString and the OpStringMut structs. The first is used to provide non-muteable access to the wrapped string, perfect for analysing it per-character.

To begin, create an OpString struct around the `String` or `&str` that you would like to wrap. For this tutorial, we wrap around `s`:
```rust
let s = "xÿz";

// Create the OpString from s
let ops = OpString::new(&s);
```
Note that the OpString only borrows `s`, meaning that we cannot deallocate `s` if we still intend to use the OpString after that.

We now have the interface ready, so we can easily loop through each character by index, by using [`len()`](https://github.com/Lut99/opstring/wiki/Opstring-struct#len---usize) and the [index operator](https://github.com/Lut99/opstring/wiki/Opstring-struct#indexindex-usize---selfoutput):
```rust
// The OpString implements 'len()' to get the number of intuitive characters.
for i in 0..ops.len() {
    // We can simply index the OpString to get the character
    println!("Character {}: {}", i, ops[i]);
}

// Prints:
// x
// ÿ  <- without OpString, this would have been split into two characters!
// z
```
Beware that the index operator will `panic!` if you pass an index that is out-of-bounds, so always make sure that your indices cannot grow too large.

Finally, the OpString struct could be easily used to determine how to slice its parent string. To do so, it provides two methods, [`translate_opstr()`](https://github.com/Lut99/opstring/wiki/Opstring-struct#translate_opstropstring_index-usize---usize) and [`translate_str()`](https://github.com/Lut99/opstring/wiki/Opstring-struct#translate_strstr_index-usize---usize):
```rust
// Translate from an OpString index to the index of that character in the parent string
let parent_i = ops.translate_opstr(i);

// Translate the index in the parent string to an OpString index
let opstring_i = ops.translate_str(parent_i);
```
