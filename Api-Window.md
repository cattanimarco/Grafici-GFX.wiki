# class `Window` 

```
class Window
  : public Vector< Range< float > >
```  

A Display [Window](#class_window) object represent an area of the display in normalized coordinates. A Display [Window](#class_window) object can be defined by one range per axis. These two ranges determines the min and max coordinates on the window.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Window`](#class_window_1a74e6087da23d3c24e9fac0245e5ec92c)`()` | 
`public inline  `[`Window`](#class_window_1a8e27abaa3fff0d1e130af6986ac0895f)`(const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & x_range,const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & y_range,`[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` rotation)` | 
`public inline  `[`Window`](#class_window_1a7551b84400b12265c3709ebee0dbde99)`(const `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` & origin,float width,float height,`[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` rotation)` | 
`public inline `[`Window`](#class_window)` & `[`set_full_screen`](#class_window_1aa2c772933190f4388671de051fb332e0)`()` | 
`public inline `[`Window`](#class_window)` & `[`set_boundaries`](#class_window_1aff0a7b3979c9d1c3d597f810c5e8083e)`(const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & x_range,const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & y_range)` | 
`public inline `[`Window`](#class_window)` `[`sub_window`](#class_window_1a6e76fbafc94563faafb3f764986e964b)`(size_t x_slices,size_t y_slices,size_t x_slice_idx,size_t y_slice_idx) const` | 
`public inline `[`Window`](#class_window)` `[`sub_window`](#class_window_1a16c63dca1a0ee9a77d94c8877429f305)`(`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > new_range_x,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > new_range_y) const` | 
`public inline `[`Window`](#class_window)` `[`transform`](#class_window_1aeec1995707a8fa8ce9bed9df19fbd4fe)`(`[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` rotation) const` | 
`public inline virtual `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`data_to_display_vector`](#class_window_1a454332d55900db8acd34bf1b4ca25488)`(float data_x,float data_y) const` | 
`public inline virtual `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`data_to_display_vector`](#class_window_1a6fceb98d70079804cb076411271a5463)`(`[`DataVector`](Grafici-Wiki/Api-DataVector.md#group___data_1gaa2dac39e5d1fe8e175fc83c2b0649e38)` vector) const` | 
`public inline virtual `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`display_to_display_vector`](#class_window_1a8585a926281239b7cea1c2e6119c8fa2)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` vector) const` | 
`public inline `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`origin`](#class_window_1a72569b1982a677ff665fdb39520f6c38)`() const` | 
`protected `[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` `[`_transform`](#class_window_1ac5341e058b9582e7e3d673a924b3bf4a) | 

## Members

#### `public inline  `[`Window`](#class_window_1a74e6087da23d3c24e9fac0245e5ec92c)`()` 

#### `public inline  `[`Window`](#class_window_1a8e27abaa3fff0d1e130af6986ac0895f)`(const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & x_range,const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & y_range,`[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` rotation)` 

#### `public inline  `[`Window`](#class_window_1a7551b84400b12265c3709ebee0dbde99)`(const `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` & origin,float width,float height,`[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` rotation)` 

#### `public inline `[`Window`](#class_window)` & `[`set_full_screen`](#class_window_1aa2c772933190f4388671de051fb332e0)`()` 

#### `public inline `[`Window`](#class_window)` & `[`set_boundaries`](#class_window_1aff0a7b3979c9d1c3d597f810c5e8083e)`(const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & x_range,const `[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > & y_range)` 

#### `public inline `[`Window`](#class_window)` `[`sub_window`](#class_window_1a6e76fbafc94563faafb3f764986e964b)`(size_t x_slices,size_t y_slices,size_t x_slice_idx,size_t y_slice_idx) const` 

#### `public inline `[`Window`](#class_window)` `[`sub_window`](#class_window_1a16c63dca1a0ee9a77d94c8877429f305)`(`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > new_range_x,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > new_range_y) const` 

#### `public inline `[`Window`](#class_window)` `[`transform`](#class_window_1aeec1995707a8fa8ce9bed9df19fbd4fe)`(`[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` rotation) const` 

#### `public inline virtual `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`data_to_display_vector`](#class_window_1a454332d55900db8acd34bf1b4ca25488)`(float data_x,float data_y) const` 

#### `public inline virtual `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`data_to_display_vector`](#class_window_1a6fceb98d70079804cb076411271a5463)`(`[`DataVector`](Grafici-Wiki/Api-DataVector.md#group___data_1gaa2dac39e5d1fe8e175fc83c2b0649e38)` vector) const` 

#### `public inline virtual `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`display_to_display_vector`](#class_window_1a8585a926281239b7cea1c2e6119c8fa2)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` vector) const` 

#### `public inline `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` `[`origin`](#class_window_1a72569b1982a677ff665fdb39520f6c38)`() const` 

#### `protected `[`WindowTransform`](Grafici-Wiki/Api-WindowTransform.md#group___display_1ga33a5c23e5798bb63b5124f988c9d2c57)` `[`_transform`](#class_window_1ac5341e058b9582e7e3d673a924b3bf4a) 

