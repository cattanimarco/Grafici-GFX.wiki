# class `DataConstant` 

```
class DataConstant
  : public DataParametric
```  

Data source returning a constant value.

Importation of librairies

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataConstant`](#class_data_constant_1a2387474d659d4f66710de0fc21809732)`(size_t size,`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val)` | Construct a new data source from a normalized data point.
`protected inline float `[`at`](#class_data_constant_1ae257726c4ce0dfa4f7d12db5ac114281)`(size_t idx  __attribute__) const` | 

## Members

#### `public inline  `[`DataConstant`](#class_data_constant_1a2387474d659d4f66710de0fc21809732)`(size_t size,`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val)` 

Construct a new data source from a normalized data point.

#### Parameters
* `size` size of the data source 

* `val` value of the normalized data source that will be returned

#### `protected inline float `[`at`](#class_data_constant_1ae257726c4ce0dfa4f7d12db5ac114281)`(size_t idx  __attribute__) const` 

