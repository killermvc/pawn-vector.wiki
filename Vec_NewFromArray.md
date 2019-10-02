# Vec_NewFromArray

`Vec:Vec_NewFromArray(const arr[], arrSize, capacity = VEC_DEFAULT_CAPACITY, bool:ordered = false, sizeIncrease = VEC_DEFAULT_INCREASE)`

Creates a new vector and initializes it with the data of an array.

## Parameters

* `const arr[]`:The array to initialize the vector with.
* `arrSize`: The length of `arr`.
* `capacity`: The size in cells of the underlying array.
* `ordered`: Whether the vector should remain ordered when removing an element
* `sizeIncrease`: How many cells the underlying array will grow if it gets full.

## Returns

* the vector id if it was able to allocate memory.
* INVALID_VECTOR_ID if it was unable to allocate memory for the vector.

## Notes

* Due to the way y_malloc works the vector's size won't be exactly capacity, but will never be lower.
