# class `DataArray` 

```
class DataArray
  : public DataSourceNorm
```  

Data source obtained from a C array.

Importation of librairies 

#### Parameters
* `T` type of the array

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataArray`](#class_data_array_1ab2e52aa940b21c8c4864843d06f0725f)`(const T * data,size_t size)` | Construct a new data source from a C array.
`public inline  `[`DataArray`](#class_data_array_1a4f6abc3069875c00c646f736358e69b6)`(const T * data,size_t size,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` | 
`public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_array_1a2286b9681a5813092a8cfcf960106cc5)`(const unsigned long idx) const` | Returns the data point at specified location idx.

## Members

#### `public inline  `[`DataArray`](#class_data_array_1ab2e52aa940b21c8c4864843d06f0725f)`(const T * data,size_t size)` 

Construct a new data source from a C array.

#### Parameters
* `data` pointer to the data array. Note that the array does not get copied. 

* `size` number of elements in the array. This will also become the size of the data source.

#### `public inline  `[`DataArray`](#class_data_array_1a4f6abc3069875c00c646f736358e69b6)`(const T * data,size_t size,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` 

#### `public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_array_1a2286b9681a5813092a8cfcf960106cc5)`(const unsigned long idx) const` 

Returns the data point at specified location idx.

#### Parameters
* `idx` position of the element to return. To be valid, idx must be between 0 and size-1. 

#### Returns
const [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) Copy of the requested element in case the provided idx is valid, INVALID_DATA_NORM otherwise.

