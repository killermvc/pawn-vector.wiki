# Vec_RemoveLast
`Vec_RemoveLast(Vec:vec, value, &index = 0)`

Removes the last occurennce of a value.

## Params
* `Vec:vec` The vector to remove from.
* `value` The value to remove.

## Returns
* `VEC_NOT_FOUND` If the value wasn't found.
* `VEC_OK` if success.
* `VEC_NOP` If `vec` is read-only.
* `VEC_INVALID` if `vec` is invalid.

## Notes
