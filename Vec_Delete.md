# Vec_Delete

`Vec_Delete(Vec:vec)`

Deletes a vector and frees the memory.

## Parameters

* `Vec:vec` the vector to delete

## Returns

* `VEC_INVALID` if the vector is invalid
* `VEC_OK` if success

## Notes

* Is important to delete vectors that are no longer used or at some point you will run out of memory.
