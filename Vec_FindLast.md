# Vec_FindLast

`Vec_FindLast(Vec:vec, value, &index = 0)`

Finds the last ocurrence of a value in the vector.

## Params

* `Vec:vec` The vector to search in.
* `value` The value to search for.
* `&index = 0` The index of the value if found.

## Returns

* `VEC_INVALID` If `vec` is invalid.
* `VEC_OK` If success.
* `VEC_NOT_FOUND` If the value wasn't found.

## Notes

* This functions performs a linear search.
