# Vec_Remove

`Vec_Remove(Vec:vec, index)`

Removes the element in the specified index from a vector.

## Parameters

* `Vec:vec` The vector to remove the element from.
* `index` The index to remove the element from.

## Returns

* `VEC_INVALID` if the vector is invalid.
* `VEC_OK` if success.

## Notes

* if vector isn't ordered last element swaps with the removed element.
* if vector is ordered all elements after the removed element are moved one cell to the left.
