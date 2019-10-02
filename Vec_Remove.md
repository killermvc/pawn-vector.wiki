# title

`Vec_Remove(Vec:vec, value, &index = 0)`

Removes the first ocurrence of value.

## Parameters

* `Vec:vec` the vector to remove from.
* `value` the value to remove.
* `&index = 0` the index of the first ocurrence of the value.

## Returns

* `VEC_INVALID` if the vec is invalid.
* `VEC_NOP` if the vector is read-only.
* `VEC_NOT_FOUND` if the value wasn't found.
* `VEC_OK` if success.

## Notes
