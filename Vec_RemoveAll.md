# Vec_RemoveAll
`Vec_RemoveAll(Vec:vec, value, &Vec:indexes = INVALID_VECTOR_ID)`

Removes all ocurrences of a value in the vector.

## Params
* `Vec:vec` The vector to remove from.
* `value` the value to remove.

## Returns
* `VEC_OK`
  * If success.
  * If the value wasn't found.
* `VEC_INVALID` If The `vec` is invalid.
* `VEC_NOP` if `vec` is read-only.

## Notes
