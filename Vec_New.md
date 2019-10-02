# Vec_New

`Vec:Vec_New(capacity = VEC_DEFAULT_CAPACITY, bool:ordered = false, sizeIncrease = VEC_DEFAULT_INCREASE)`

Creates a new Vector.

## Parameters

* `capacity`: Size of the underlying vector.
* `ordered`: Whether the vector should remain ordered when removing a value.
* `sizeIncrease`: How many cells the underlying array will grow if it gets full.

## Returns

* The vector if it was able to allocate memory for the vector.
* `INVALID_VECTOR_ID` if was unable to allocate memory for the vector.

## Notes

* Due to the way y_malloc works the vector's size won't be exactly `capacity`, but will never be lower.
