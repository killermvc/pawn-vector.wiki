# Vec_AppendVector

`Vec_AppendVector(Vec:vec, Vec:toAppend, start = 0, end = 0)`

Appends a all elements of a vector to the end of the vector

## Parameters

* `Vec:vec` The vector to append to.
* `Vec:toAppend` The vector to append from.
* `start = 0` index to start appending from.
* `end = 0` index to stop appending.

## Returns

* `VEC_NOP`
  * if `vec` is readonly.
  * if `vec` has a fixed size and there is no space for all the elements
* `VEC_NOALLOC` if `vec` couldn't be resized.
* `VEC_OK` if success.

## Notes
