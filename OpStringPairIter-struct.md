The OpStringPairIter struct is one of the two non-muteable iterators over the [OpString struct](https://github.com/Lut99/opstring/wiki/OpString-struct). Specifically, it returns pairs of `(index, char)`, where the index refers to that character's start position in the parent string of the OpString.

## Signature
```rust
OpStringPairIter<'a>
```
Here `'a` is the lifetime parameter for the struct. Since its an iterator for an OpString, its lifetime is the same as that of the OpString, and since the OpString's lifetime depends on its parent string, this is the lifetime the iterator will eventually have.

## Methods
### Static methods
The OpStringPairIter struct does not implement any static methods.

### Non-static methods
The OpStringPairIter struct does not implement any non-static methods of its own.

## Traits
### Iterator
- #### `type Item = &'a (usize, &'a str)`
  The iterator's return type is a reference to a tuple of an index and the character. The index is a `usize`, while the character is a slice of the parent string of the OpString we iterate over. All reference have the lifetime of the parent string.
- #### `next() -> std::option::Option<Self::Item>`
  Returns the next `(index, char)` pair in the iterator as an Option. If the Iterator has reached the end and there are no more pairs, returns `None` instead.