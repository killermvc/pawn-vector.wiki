# Vec_AppendArray

`Vec_AppendArray(Vec:vec, const arr[], arrSize = sizeof arr)`

Appends an array to the end of the vector.

## Parameters

* `Vec:vec` The vector to append to.
* `const arr[]` The array to append.
* `arrSize` The size of the array.

## Returns

* `VEC_INVALID` if `vec` is invalid.
* `VEC_NOALLOC` if unable to allocate more memory for the value.
* `VEC_OK` if success.

## Notes
