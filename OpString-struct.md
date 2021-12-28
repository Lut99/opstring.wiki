One of the two main classes in the OpString library is the OpString struct. It is basically the main thing that the library adds.

## Signature
The signature for the OpString struct is: `OpString<'a>`. Here `'a` is the lifetime parameter for the struct. Since it borrows the parent string instead of copying it, its lifetime is the one that should be passed. That means that, as long as you're using the OpString, **you should not change the parent string**, or the OpString will go out-of-sync and display incorrect results.

## Methods
### Static methods
- #### `new(s: &'a str) -> OpString`

  The `new()` method is the constructor for the OpString struct. It takes a reference to the parent `s` it wraps, and then internally generates the list of intuitive characters that it can later index. This building of the list is done using the [`unicode-segmentation`](https://docs.rs/unicode-segmentation/latest/unicode_segmentation/) package, meaning that each character is really a graphene.

### Non-static methods
- #### `parent() -> &'a str`

  The `parent()` method simply returns a reference to the OpString's parent. This way, only the OpString needs to be passed to a function to also access its parent for slicing.

- #### `first() -> &'a str`

  Returns a reference to the first intuitive character in the string. If the string is empty, returns a reference to the empty string instead.

- #### `last() -> &'a str`

  Returns a reference to the last intuitive character in the string. If the string is empty, returns a reference to the empty string instead.

- #### `iter() -> OpStringPairIter<'a>`

  Returns a new [`OpStringPairIter`](https://github.com/Lut99/opstring/wiki/OpStringPairIter-struct) iterator over this OpString. See that class for more information.

- #### `chars() -> OpStringCharIter<'a>`
  Returns a new [`OpStringCharIter`](https://github.com/Lut99/opstring/wiki/OpStringCharIter-struct) iterator over this OpString. See that class for more information.

- #### `translate_opstr(opstring_index: usize) -> usize`
  Translates the given OpString struct-index to the start index of that character in the parent string. Very useful if you want to slice the parent string based on analysis done on an OpString. If you pass an OpString index that is too large, returns the first index after the parent string instead (i.e., its size).

- #### `translate_str(str_index: usize) -> usize`
  Translates the given parent index to the index of the character which is referred. Note that this process is done by binning; i.e., if you reference the middle of a character in the OpString, you will be returned that character's index.  
If you pass a parent string index that is too large, returns the first index after the OpString (i.e., its size).
- #### `len() -> usize`
  Returns the number of characters in the OpString.

## Traits
### `Debug`
The Debug trait is automatically derived, and will thus behave as expected.

### `fmt::Display`
- #### `fmt(f: &mut fmt::Formatter) -> fmt::Result`
  Writes a string representation of the OpString to the given formatter. For the OpString, this is just writing its parent string.

### `ops::Index`
- #### `type Output = &'a str`
  The Index operator for the OpString returns the character as slices in the parent string.
- #### `index(index: usize) -> &Self::Output`
  Returns the `index`'th character in the OpString. If the index is out-of-bounds, `panic!`s instead, so use `len()` to make sure it never goes out-of-range.