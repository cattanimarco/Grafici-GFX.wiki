# class `Range` 

Object representing a range between a min and a max limits.

#### Parameters
* `T` type of the values of the range

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public T `[`low`](#class_range_1a660863b7534a22f8c92e3228be8fa341) | 
`public T `[`high`](#class_range_1a6e9751a374fcce58af0b3168ae198f4f) | 
`public  `[`Range`](#class_range_1a7ab5dcb23832d97c93455085318315dc)`() = default` | 
`public inline  `[`Range`](#class_range_1a049caaca7935f1372afab0d85731907d)`(const T low,const T high)` | Construct a new [Range](#class_range) object.
`public inline T `[`delta`](#class_range_1a8d1c62e78301ad810b021da05ce8a59a)`() const` | Return the difference between the higher and the lower limits.
`public inline T `[`mid`](#class_range_1a7ff57b07c36efb4a3cbe7ddc2fe90bc8)`() const` | Return the middle point between the higher and the lower limits computed as (lower + higher)/2.
`public inline void `[`update`](#class_range_1adfc4e4f29e56f6f7894e0c40dd8b5cbd)`(const T value)` | Adjust the range limits to include a given value.
`public inline float `[`value_to_norm`](#class_range_1a3326d0ef82f3cadb994a9fac09a54d20)`(const T value) const` | Map a given value to a normalized number.
`public inline T `[`norm_to_value`](#class_range_1a77974dbd35639f9c754fa013f2f82be4)`(const float value) const` | Map a normalized number to a value within the range limits.
`public inline void `[`sort`](#class_range_1a9d209e3381cbe41f9fd5868ed9d291da)`()` | Ensure the range limits are in the correcdt order, i.e. lower < higher.
`public inline bool `[`contains`](#class_range_1a7a16ab26de4ed1768feeb371158058f9)`(const T value) const` | Check a given value is inside of the range.
`public inline T `[`trim`](#class_range_1a073b965cbbcdf0ef81ad9393e00aca9e)`(const T & value) const` | Trim a given value to the limits of the range.
`public inline `[`Range`](#class_range)`< T > `[`operator+`](#class_range_1aaf136bb412e76babed9a6463166b5c6e)`(const `[`Range`](#class_range)`< T > & other)` | Implement set union for the sum of ranges.

## Members

#### `public T `[`low`](#class_range_1a660863b7534a22f8c92e3228be8fa341) 

#### `public T `[`high`](#class_range_1a6e9751a374fcce58af0b3168ae198f4f) 

#### `public  `[`Range`](#class_range_1a7ab5dcb23832d97c93455085318315dc)`() = default` 

#### `public inline  `[`Range`](#class_range_1a049caaca7935f1372afab0d85731907d)`(const T low,const T high)` 

Construct a new [Range](#class_range) object.

#### Parameters
* `low` lower limit of the range 

* `high` higher limit of the range

#### `public inline T `[`delta`](#class_range_1a8d1c62e78301ad810b021da05ce8a59a)`() const` 

Return the difference between the higher and the lower limits.

#### Returns
T difference between the higher and the lower limits

#### `public inline T `[`mid`](#class_range_1a7ff57b07c36efb4a3cbe7ddc2fe90bc8)`() const` 

Return the middle point between the higher and the lower limits computed as (lower + higher)/2.

#### Returns
T middle point between the higher and the lower limits

#### `public inline void `[`update`](#class_range_1adfc4e4f29e56f6f7894e0c40dd8b5cbd)`(const T value)` 

Adjust the range limits to include a given value.

#### Parameters
* `value` value to be included in the range limits

#### `public inline float `[`value_to_norm`](#class_range_1a3326d0ef82f3cadb994a9fac09a54d20)`(const T value) const` 

Map a given value to a normalized number.

#### Parameters
* `value` Value to be mapped. In case this value is outside of the range limits it will be clipped before being mapped. 

#### Returns
float Normalized mapped value in the range [0,1].

#### `public inline T `[`norm_to_value`](#class_range_1a77974dbd35639f9c754fa013f2f82be4)`(const float value) const` 

Map a normalized number to a value within the range limits.

#### Parameters
* `value` normalized number. In case this value is outside of the [0,1] range, it will be clipped before being mapped. 

#### Returns
T value within the range limits coreesponding to the given normalized value

#### `public inline void `[`sort`](#class_range_1a9d209e3381cbe41f9fd5868ed9d291da)`()` 

Ensure the range limits are in the correcdt order, i.e. lower < higher.

#### `public inline bool `[`contains`](#class_range_1a7a16ab26de4ed1768feeb371158058f9)`(const T value) const` 

Check a given value is inside of the range.

#### Parameters
* `value` value to check 

#### Returns
true, if the given value is inside the range (including the limits) 

#### Returns
false, if the given value is outside of the range

#### `public inline T `[`trim`](#class_range_1a073b965cbbcdf0ef81ad9393e00aca9e)`(const T & value) const` 

Trim a given value to the limits of the range.

#### Parameters
* `value` value to be trimmed 

#### Returns
T value that is guaranteed to be within the range

#### `public inline `[`Range`](#class_range)`< T > `[`operator+`](#class_range_1aaf136bb412e76babed9a6463166b5c6e)`(const `[`Range`](#class_range)`< T > & other)` 

Implement set union for the sum of ranges.

#### Parameters
* `other` the other range to unite 

#### Returns
Range<T> the union of the two ranges

