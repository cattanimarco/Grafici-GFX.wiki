# class `ColorMapConstant` 

```
class ColorMapConstant
  : public ColorMap
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ColorMapConstant`](#class_color_map_constant_1aa42885825a33f7c6fb4460f47f3fec6d)`(const `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color)` | 
`public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`index_to_color`](#class_color_map_constant_1ac5526a081a15c5524fb89ecfdbdde76d)`(size_t index) const` | Return an R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map and the given index.
`public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`norm_to_color`](#class_color_map_constant_1a8b0984b77fa30695072fcfe1b5ccda34)`(`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val) const` | Translate a [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) object into a R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map.

## Members

#### `public inline  `[`ColorMapConstant`](#class_color_map_constant_1aa42885825a33f7c6fb4460f47f3fec6d)`(const `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color)` 

#### `public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`index_to_color`](#class_color_map_constant_1ac5526a081a15c5524fb89ecfdbdde76d)`(size_t index) const` 

Return an R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map and the given index.

#### Parameters
* `index` 

#### Returns
R5G6B5

#### `public inline virtual `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`norm_to_color`](#class_color_map_constant_1a8b0984b77fa30695072fcfe1b5ccda34)`(`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val) const` 

Translate a [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) object into a R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map.

#### Parameters
* `val` 

#### Returns
R5G6B5

