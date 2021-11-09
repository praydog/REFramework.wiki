## Fields
* `x: number`
* `y: number`
* `z: number`
* `w: number`

## Methods

### `self:to_mat4()`
Returns a `Matrix4x4f` built from `self`.

### `self:inverse()`
Returns a `Quaternion` that is the inverse of `self`.

### `self:invert()`
Inverts `self`. Returns nothing.

### `self:normalize()`
Normalizes `self`. Returns nothing.

### `self:normalized()`
Returns a `Quaternion` that is the normalization of `self`.

## Meta-methods

### `Quaternion * Quaternion`
`Quaternion` multiplication.

### `Quaternion * Vector3f`
`Quaternion` `Vector3f` multiplication.

### `Quaternion * Vector4f`
`Quaternion` `Vector4f` multiplication.

### `Quaternion[]`
`Quaternion` element indexing. Valid range is `[0, 4)`.