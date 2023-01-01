# class `ColorMap` 

[ColorMap](#class_color_map) interface.

## Members

___
`public `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`index_to_color`](#class_color_map_1ae71738f9ef7556a3df808979aadeadba)`(size_t index) const`

Return an R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map and the given index.

#### Parameters
* `index` 

#### Returns
R5G6B5

___
`public `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` `[`norm_to_color`](#class_color_map_1a8711450d302779671232dc3a59e854ca)`(`[`DataNorm`](Grafici-Wiki/Api-DataNorm.md#class_data_norm)` val) const`

Translate a [DataNorm](Grafici-Wiki/Api-DataNorm.md#class_data_norm) object into a R5G6B5 color according to the [Color](Grafici-Wiki/Api-Color.md#class_color) Map.

#### Parameters
* `val` 

#### Returns
R5G6B5

