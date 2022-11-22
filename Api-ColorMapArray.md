# class `ColorMapArray` 

```
class ColorMapArray
  : public ColorMap
```  

[Color](Grafici-Wiki/Api-Color.md#class_color) Map Array.

#### Parameters
* `N` Size of the [Color](Grafici-Wiki/Api-Color.md#class_color) Map array

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<>`  <br/>`inline  `[`ColorMapArray`](#class_color_map_array_1a79d7c8db6dc2e7451c3e601ebc600483)`(T... args)` | Construct a new [Color](Grafici-Wiki/Api-Color.md#class_color) Map Array object.
`public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`index_to_color`](#class_color_map_array_1aae4886a77c36a3eb34d918529e22d265)`(size_t index) const` | Return an R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map and the given index.
`public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`norm_to_color`](#class_color_map_array_1ad38ac3a8dea9c006486ca8b425b7a4e7)`(`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val) const` | Translate a [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) object into a R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map.

## Members

#### `public template<>`  <br/>`inline  `[`ColorMapArray`](#class_color_map_array_1a79d7c8db6dc2e7451c3e601ebc600483)`(T... args)` 

Construct a new [Color](Grafici-Wiki/Api-Color.md#class_color) Map Array object.

#### Parameters
* `[Color](Grafici-Wiki/Api-Color.md#class_color)` 

#### Parameters
* `args`

#### `public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`index_to_color`](#class_color_map_array_1aae4886a77c36a3eb34d918529e22d265)`(size_t index) const` 

Return an R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map and the given index.

#### Parameters
* `index` 

#### Returns
R5G6B5

#### `public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`norm_to_color`](#class_color_map_array_1ad38ac3a8dea9c006486ca8b425b7a4e7)`(`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val) const` 

Translate a [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) object into a R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map.

#### Parameters
* `val` 

#### Returns
R5G6B5

