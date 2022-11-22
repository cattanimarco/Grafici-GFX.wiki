# class `DataResize` 

```
class DataResize
  : public DataSourceNorm
```  

Data source generated from resizing another data source.

Importation of librairies

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataResize`](#class_data_resize_1afc10e82421ab90be85372604d08b6a51)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & source,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` | Construct a new Data Resize object.
`public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_resize_1aef378762cb36336080bfa96055f3a7e3)`(const unsigned long idx) const` | Return a data point.

## Members

#### `public inline  `[`DataResize`](#class_data_resize_1afc10e82421ab90be85372604d08b6a51)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & source,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` 

Construct a new Data Resize object.

#### Parameters
* `source` 

* `range` Normally a data source outputs values from 0 to 1. The output values of this data source will be dicated by parameter 'range'

#### `public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_resize_1aef378762cb36336080bfa96055f3a7e3)`(const unsigned long idx) const` 

Return a data point.

#### Parameters
* `idx` index of the requested data point. Indext must be between 0 and size-1. 

#### Returns
const T

