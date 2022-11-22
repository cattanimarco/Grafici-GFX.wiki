# class `DataSelect` 

```
class DataSelect
  : public DataSourceNorm
```  

Data source generated from selecting a component from a vector data source.

Importation of librairies

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataSelect`](#class_data_select_1a5f25eb962c6e71b6c07565d2a428b68b)`(const `[`DataSource](Grafici-Wiki/Api-DataSource.md#class_data_source)< [DataVector`](Grafici-Wiki/Api-DataVector.md#group___data_1gaa2dac39e5d1fe8e175fc83c2b0649e38)` > & source,VectorComponents selection)` | 
`public inline virtual const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > `[`range`](#class_data_select_1adf86a97c9c04cfa90404dbb80e03ddea)`() const` | Return the range of the [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) data point.
`public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_select_1a401e7d26d503f5a55613a14999f9c8af)`(const unsigned long idx) const` | Return a data point.

## Members

#### `public inline  `[`DataSelect`](#class_data_select_1a5f25eb962c6e71b6c07565d2a428b68b)`(const `[`DataSource](Grafici-Wiki/Api-DataSource.md#class_data_source)< [DataVector`](Grafici-Wiki/Api-DataVector.md#group___data_1gaa2dac39e5d1fe8e175fc83c2b0649e38)` > & source,VectorComponents selection)` 

#### `public inline virtual const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > `[`range`](#class_data_select_1adf86a97c9c04cfa90404dbb80e03ddea)`() const` 

Return the range of the [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) data point.

#### Returns
const [Range<float>](Grafici-Wiki/Api-Range.md#class_range)

All [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) data points in a [DataSourceNorm](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm) share the same range. This is in order to make the the normalized value of data points comparable.

#### `public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_select_1a401e7d26d503f5a55613a14999f9c8af)`(const unsigned long idx) const` 

Return a data point.

#### Parameters
* `idx` index of the requested data point. Indext must be between 0 and size-1. 

#### Returns
const T

