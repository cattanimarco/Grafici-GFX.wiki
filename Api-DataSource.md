# class `DataSource` 

Interface for data sources.

#### Parameters
* `T` type of the source data points

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataSource`](#class_data_source_1adf129302371782eee2e78bc4af6196f8)`(size_t n)` | Create a data source with n data points.
`public const T `[`operator[]`](#class_data_source_1aa53251f48bcae0fe424b4fd8f7b223be)`(const unsigned long idx) const` | Return a data point.
`public inline virtual const size_t & `[`size`](#class_data_source_1a5ddf3f13b4ab2884c950b0f7adfdfec0)`() const` | Return the number of data points in the data source.
`protected size_t `[`_size`](#class_data_source_1a30dd03e7428c88973eb7ba550a717f73) | 

## Members

#### `public inline  `[`DataSource`](#class_data_source_1adf129302371782eee2e78bc4af6196f8)`(size_t n)` 

Create a data source with n data points.

#### Parameters
* `n` size of the data source

#### `public const T `[`operator[]`](#class_data_source_1aa53251f48bcae0fe424b4fd8f7b223be)`(const unsigned long idx) const` 

Return a data point.

#### Parameters
* `idx` index of the requested data point. Indext must be between 0 and size-1. 

#### Returns
const T

#### `public inline virtual const size_t & `[`size`](#class_data_source_1a5ddf3f13b4ab2884c950b0f7adfdfec0)`() const` 

Return the number of data points in the data source.

#### Returns
const size_t&

#### `protected size_t `[`_size`](#class_data_source_1a30dd03e7428c88973eb7ba550a717f73) 

