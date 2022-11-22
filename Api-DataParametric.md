# class `DataParametric` 

```
class DataParametric
  : public DataSourceNorm
```  

Interface for generated data sources.

Importation of librairies

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataParametric`](#class_data_parametric_1a7c1dabe5c4d326d43668bd359520f7c3)`(size_t size)` | 
`public inline  `[`DataParametric`](#class_data_parametric_1a818585603773683dbdca4c23bbe37aa2)`(size_t size,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` | 
`public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_parametric_1a9de12457570065becc41626fcb51f320)`(const unsigned long idx) const` | Return a data point.
`protected float `[`at`](#class_data_parametric_1a30ce6c1f8a48a3accb89c16780b1b9a1)`(size_t idx) const` | 
`protected inline virtual void `[`update_range`](#class_data_parametric_1a988c3f474820873a00e9979b32cae73a)`()` | 

## Members

#### `public inline  `[`DataParametric`](#class_data_parametric_1a7c1dabe5c4d326d43668bd359520f7c3)`(size_t size)` 

#### `public inline  `[`DataParametric`](#class_data_parametric_1a818585603773683dbdca4c23bbe37aa2)`(size_t size,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` 

#### `public inline virtual const `[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` `[`operator[]`](#class_data_parametric_1a9de12457570065becc41626fcb51f320)`(const unsigned long idx) const` 

Return a data point.

#### Parameters
* `idx` index of the requested data point. Indext must be between 0 and size-1. 

#### Returns
const [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm)

#### `protected float `[`at`](#class_data_parametric_1a30ce6c1f8a48a3accb89c16780b1b9a1)`(size_t idx) const` 

#### `protected inline virtual void `[`update_range`](#class_data_parametric_1a988c3f474820873a00e9979b32cae73a)`()` 

