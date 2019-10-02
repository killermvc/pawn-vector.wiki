# Vec_Resize

`Vec_Resize(Vec:vec, newSize)`

Changes the capacity of the vector

## Parameters

* `Vec:vec` The vector to resize.
* `newSize` The value to set the capacity of the vector.

## Returns

* `VEC_OK` if success.
* `VEC_INVALID` if `vec` isn't a valid vector.
* `VEC_NOALLOC`
  * if `newSize`< length of the vector.
  * if unable to allocate more memory for the vector.

## Notes

* Due to the way y_malloc works the capacity of the vector may not be exactly `newSize` but will never be lower.
