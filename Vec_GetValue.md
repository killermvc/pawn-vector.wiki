# Vec_GetValue

`Vec_GetValue(Vec:vec, index)`

Gets the value stored in the specified index of the vector.

## Parameters

* `Vec:vec` The vector to get the value from.
* `index` The index of the value.

## Returns

* `VEC_INVALID` if the vector is invalid.
* `VEC_NOALLOC` if `index` is greater than or equal to the capacity of the vector.

## Notes

* `VEC_INVALID` and `VEC_NOALLOC` are indistinguishable from a valid value stored in the vector so you might want to check that the vector is valid and that the index is less than the capacity of the vector before using this function.
