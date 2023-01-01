# class `DataSourceNorm` 

```
class DataSourceNorm
  : public DataSource< DataNorm >
```  

Data sources with normalized data points.

## Members

___
`public inline  `[`DataSourceNorm`](#class_data_source_norm_1a417e3e447796cf19b11827dd804ca48f)`(size_t n)`

Create a data source with n [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) data points.

#### Parameters
* `n` size of the data source

___
`public inline  `[`DataSourceNorm`](#class_data_source_norm_1a855730816e6230f89cb30253bb16b6b7)`(size_t n,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)`

___
`public inline virtual const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > `[`range`](#class_data_source_norm_1a783cda59fbe99f223bae998f223aaf83)`() const`

Return the range of the [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) data point.

#### Returns
const [Range<float>](Grafici-Wiki/Api-Range.md#class_range)

All [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) data points in a [DataSourceNorm](#class_data_source_norm) share the same range. This is in order to make the the normalized value of data points comparable.

___
`protected `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > `[`_range`](#class_data_source_norm_1ae1d1eb317bd51c4473a6d55a18bd88cc)

___
`protected inline const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`float_to_data_norm`](#class_data_source_norm_1ad850df1f939b2043ab5659cd3e259bfd)`(float val) const`

Utility function to return a [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) from a float value.

#### Parameters
* `val` value to encapsulate in the [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm)

#### Returns
const [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm)

