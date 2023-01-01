# class `DisplayDriver` 

## Members

___
`public inline  `[`DisplayDriver`](#class_display_driver_1a88dd6021858349035b0a3371cfde04af)`(Adafruit_GFX & driver)`

___
`public inline void `[`draw_line`](#class_display_driver_1a707b6c40be6e20c285474c8fce59356c)`(const `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_a,const `[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_b,const `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color_a,const `[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color_b,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`fill_triangle`](#class_display_driver_1a0f86f48204d437c7df08cdd284569240)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_a,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_b,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_c,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`draw_circle`](#class_display_driver_1a0045518fcff078fb1447933ba5e0fbaf)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_center,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_radius,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`draw_polygon`](#class_display_driver_1a7d43936a17b0b7664aa692f84f92451c)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_center,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_radius,size_t sides,float rotation,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`draw_rect`](#class_display_driver_1afe6ae8e634042d223fd8d5f9fc706192)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` bottom_left,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` top_right,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`draw_rect`](#class_display_driver_1ae3564e59751ee285e6bac71ce19f1f03)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` bottom_left,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` bottom_right,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` top_left,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` top_right,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window) const`

___
`public inline void `[`fill_rect`](#class_display_driver_1a5d95148ad9e9350f87b3501ea2348520)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` bottom_left,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` top_right,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`fill_rect`](#class_display_driver_1a9edd7bd611edf4dd74fdb73a9a1efebc)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` bottom_left,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` bottom_right,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` top_left,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` top_right,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,size_t segments) const`

___
`public inline void `[`fill_polygon`](#class_display_driver_1a85044e0cf57b70dfeb31ea85a97dc170)`(`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_center,`[`DisplayVector`](Grafici-Wiki/Api-DisplayVector.md#group___display_1ga08ac5aae6847fc1b98cdf933cbe1ee11)` display_radius,unsigned int sides,float rotation,`[`Color`](Grafici-Wiki/Api-Color.md#class_color)` color,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window) const`

