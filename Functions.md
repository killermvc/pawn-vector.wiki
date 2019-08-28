Vec:Vec_New(capacity = VEC_DEFAULT_CAPACITY, bool:ordered = false, sizeIncrease = VEC_DEFAULT_INCREASE)

Vec:Vec_NewFromArray(const arr[], arrSize, capacity = VEC_DEFAULT_CAPACITY, bool:ordered = false, sizeIncrease = VEC_DEFAULT_INCREASE)

Vec_GetLength(Vec:vec)

Vec_GetCapacity(Vec:vec)

bool:Vec_IsOrdered(Vec:vec)

bool:Vec_ToggleOrdered(Vec:vec, bool:toggle)

Vec_Resize(Vec:vec, newSize)

Vec_Append(Vec:vec, value)

Vec_AppendFloat(Vec:vec, Float:value)

Vec_AppendVec(Vec:vec, Vec:value)

Vec:AppendBool(Vec:vec, bool:value)

Vec_AppendArray(Vec:vec, const arr[], arrSize = sizeof arr)

Vec_AppendString(Vec:vec, const str[], arrSize = sizeof str)

Vec_GetValue(Vec:vec, index)

bool:Vec_GetValueBool(Vec:vec, index)

Vec:Vec_GetValueVec(Vec:vec, index)

bool:Vec_GetValueFloat(Vec:vec, index)

Vec_SetValue(Vec:vec, index, value)

Vec_SetValueFloat(Vec:vec, index, Float:value)

Vec_SetValueVec(Vec:vec, index, Vec:value)

Vec_SetValueBool(Vec:vec, index, bool:value)

Vec_Remove(Vec:vec, index)

Vec_ChangeString(Vec:vec, const str[], len = -1)

Vec_Delete(Vec:vec)