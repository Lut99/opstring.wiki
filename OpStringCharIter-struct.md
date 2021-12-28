The OpStringCharIter struct is one of the two non-muteable iterators over the [OpString struct](https://github.com/Lut99/opstring/wiki/OpString-struct). Specifically, it only returns the characters in the OpString, saving some boilerplate code if the indices in the parent string aren't needed.

## Signature
```rust
OpStringCharIter<'a>
```
Here `'a` is the lifetime parameter for the struct. Since its an iterator for an OpString, its lifetime is the same as that of the OpString, and since the OpString's lifetime depends on its parent string, this is the lifetime the iterator will eventually have.

## Methods
### Static methods
The OpStringCharIter struct does not implement any static methods.

### Non-static methods
The OpStringCharIter struct does not implement any non-static methods of its own.

## Traits
### Iterator
- #### `type Item = &'a str`
  The iterator's return type is a slice of the character in the parent string of the OpString we iterate over.
- #### `next() -> std::option::Option<Self::Item>`
  Returns the next character slice in the iterator as an Option. If the Iterator has reached the end and there are no more pairs, returns `None` instead.