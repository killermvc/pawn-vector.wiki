`Vec_GetString(Vec:vec,index)`

Returns the string stored in the vector starting from `index`.

## Parameters
* `Vec:vec` the vector to get the string from.
* `index` the index from which the returned string should start.
## Returns
* the string stored in the vector starting from `index`
## Notes
* This function is a macro. May give weird compiler errors if used incorrectly, for instance `Vec_GetString(aVector)` (notice the index wasn't specified) will give `(error) undefined symbol "Vec_GetString"`.
* If passed a vector that doesn't store an string but just a bunch of values this function will return those value.