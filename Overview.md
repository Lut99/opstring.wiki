This page contains an overview of what specifically the OpString library provides.

## Modules
The OpString library does not provide any nested modules.

## Structs
### [`OpString`](https://github.com/opstring/wiki/OpString_struct)
This is a read-only wrapper around a normal string(-reference), and provides an efficient and more intuitive interface around the multi-byte characters as present in Rust. The only downside is that it isn't particularly memory efficient, as it stores one reference per conceptual character and also its index in the original string.

See its [page](https://github.com/opstring/wiki/OpString_struct) for more information.

### [`OpStringPairIter`](https://github.com/opstring/wiki/OpStringPairIter_struct)
This is one of the two iterators for the OpString. This version returns a pair of (index, char) for each character in the OpString, where the index refers to that character's location in the original parent string.

See its [page](https://github.com/opstring/wiki/OpStringPairIter_struct) for more information.

### [`OpStringCharIter`](https://github.com/opstring/wiki/OpStringCharIter_struct)
This is one of the two iterators for the OpString. This version returns a only the character for each character in the OpString. This can make code a bit shorter than with the OpStringPairIter if the extra indices aren't required.

See its [page](https://github.com/opstring/wiki/OpStringCharIter_struct) for more information.

## Functions
There are no separate functions provided by the OpString library.