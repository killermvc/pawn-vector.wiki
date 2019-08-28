`Vec:Vec_New(capacity = VEC_DEFAULT_CAPACITY, bool:ordered = false, sizeIncrease = VEC_DEFAULT_INCREASE)`

Creates a new Vector.

## Parameters
* `capacity`: Size of the underlying vector.
* `ordered`: Whether the vector should remain ordered when removing a value.
* `sizeIncrease`: How many cells the underlying array will grow if it gets full.

## Notes

* Due to the way y_malloc works the vector's size won't be exactly capacity, but it will at least capacity.