# class `DataArrayXY` 

```
class DataArrayXY
  : public DataSource< DataVector >
```  

Data source obtained from a C array.

Importation of librairies 

#### Parameters
* `T` type of the array

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataArrayXY`](#class_data_array_x_y_1a5db6d00c150d03b56c49a06322a928d6)`(const T * data,size_t size)` | Construct a new data source from a C array.
`public inline  `[`DataArrayXY`](#class_data_array_x_y_1a93813226cdb83dc7e28fd173ce5395f3)`(const T * data,size_t size,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` | 
`public inline virtual const `[`DataVector`](Grafici-Wiki/Api-DataVector.md#group___data_1gaa2dac39e5d1fe8e175fc83c2b0649e38)` `[`operator[]`](#class_data_array_x_y_1a91976057b1370fa2113aaf35ea9ca942)`(const unsigned long idx) const` | Return a data point.
`public inline `[`DataSelect`](Grafici-Wiki/Api-DataSelect.md#class_data_select)` `[`x`](#class_data_array_x_y_1a6cb1e39af2eca11819c70d113ae027bb)`() const` | 
`public inline `[`DataSelect`](Grafici-Wiki/Api-DataSelect.md#class_data_select)` `[`y`](#class_data_array_x_y_1aa9da2835401c8b115ad923936f73e139)`() const` | 

## Members

#### `public inline  `[`DataArrayXY`](#class_data_array_x_y_1a5db6d00c150d03b56c49a06322a928d6)`(const T * data,size_t size)` 

Construct a new data source from a C array.

#### Parameters
* `data` pointer to the data array. Note that the array does not get copied. 

* `size` number of elements in the array. This will also become the size of the data source.

#### `public inline  `[`DataArrayXY`](#class_data_array_x_y_1a93813226cdb83dc7e28fd173ce5395f3)`(const T * data,size_t size,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` 

#### `public inline virtual const `[`DataVector`](Grafici-Wiki/Api-DataVector.md#group___data_1gaa2dac39e5d1fe8e175fc83c2b0649e38)` `[`operator[]`](#class_data_array_x_y_1a91976057b1370fa2113aaf35ea9ca942)`(const unsigned long idx) const` 

Return a data point.

#### Parameters
* `idx` index of the requested data point. Indext must be between 0 and size-1. 

#### Returns
const T

#### `public inline `[`DataSelect`](Grafici-Wiki/Api-DataSelect.md#class_data_select)` `[`x`](#class_data_array_x_y_1a6cb1e39af2eca11819c70d113ae027bb)`() const` 

#### `public inline `[`DataSelect`](Grafici-Wiki/Api-DataSelect.md#class_data_select)` `[`y`](#class_data_array_x_y_1aa9da2835401c8b115ad923936f73e139)`() const` 

