`Vec_GetString(Vec:vec,index)`

Returns the string stored in the vector starting from `index`.

## Parameters
## Returns
## Notes
* This function is a macro. May give weird compiler errors if used incorrectly, for instance `Vec_GetString(aVector)` (notice the index wasn't specified) will give `(error) undefined symbol "Vec_GetString"`.