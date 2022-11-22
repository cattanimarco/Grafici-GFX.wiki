# class `Grafici` 

Object representing the [Grafici](#class_grafici) plotting library.

Importation of librairies

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Grafici`](#class_grafici_1a20e5ae37c93c53c9bf6284341d7aa64f)`(Adafruit_GFX & hal)` | Construct a new [Grafici](#class_grafici) object.
`public inline void `[`set_color_map`](#class_grafici_1aec5fbce89bdecf459cd5ce0c324b1146)`(const `[`ColorMap`](Grafici-Wiki/Api-ColorMap.md#class_color_map)` & c)` | Set the default color map for plotting.
`public inline void `[`set_axis`](#class_grafici_1a9d7d8a5c316bde2d3507f8d66caa7f7c)`(`[`PlotAxisOpts`](Grafici-Wiki/Api-PlotAxisOpts.md#struct_plot_axis_opts)` opts)` | Set the properties for the plot axis. If this funtion is not called, the default options are used, i.e. rows=0, columns=0, and style=none.
`public inline void `[`line`](#class_grafici_1aa98d19c41d40592e80e8c3eea66936ca)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & x,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & y,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & c,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,const `[`PlotLineOpts`](Grafici-Wiki/Api-PlotLineOpts.md#class_plot_line_opts)` opts)` | Plot a line on the display.
`public inline void `[`bar`](#class_grafici_1ad1e44aafaecaa44de67c0481fca2377d)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & x,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & y,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & c,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,const `[`PlotBarOpts`](Grafici-Wiki/Api-PlotBarOpts.md#class_plot_bar_opts)` opts)` | Plot a set of bars on the display.
`public inline void `[`scatter`](#class_grafici_1a9f66a8dfcc3464b14402ce1d12522e80)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & x,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & y,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & c,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & s,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,const `[`PlotScatterOpts`](Grafici-Wiki/Api-PlotScatterOpts.md#struct_plot_scatter_opts)` opts)` | Plot a set of markers on the display.

## Members

#### `public inline  `[`Grafici`](#class_grafici_1a20e5ae37c93c53c9bf6284341d7aa64f)`(Adafruit_GFX & hal)` 

Construct a new [Grafici](#class_grafici) object.

#### Parameters
* `hal` reference to the Adafruit_GFX display driver

#### `public inline void `[`set_color_map`](#class_grafici_1aec5fbce89bdecf459cd5ce0c324b1146)`(const `[`ColorMap`](Grafici-Wiki/Api-ColorMap.md#class_color_map)` & c)` 

Set the default color map for plotting.

#### Parameters
* `c` reference to the color map

#### `public inline void `[`set_axis`](#class_grafici_1a9d7d8a5c316bde2d3507f8d66caa7f7c)`(`[`PlotAxisOpts`](Grafici-Wiki/Api-PlotAxisOpts.md#struct_plot_axis_opts)` opts)` 

Set the properties for the plot axis. If this funtion is not called, the default options are used, i.e. rows=0, columns=0, and style=none.

#### Parameters
* `opts` axis properties

#### `public inline void `[`line`](#class_grafici_1aa98d19c41d40592e80e8c3eea66936ca)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & x,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & y,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & c,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,const `[`PlotLineOpts`](Grafici-Wiki/Api-PlotLineOpts.md#class_plot_line_opts)` opts)` 

Plot a line on the display.

#### Parameters
* `x` Data source for the x axis 

* `y` Data source for the y axis 

* `c` Data source for the color of the line segments. Note that the final color is a function of the color map set via [set_color_map](Grafici-Wiki/Api-set_color_map.md#class_grafici_1aec5fbce89bdecf459cd5ce0c324b1146) and the value from c 

* `window` Optional drawing region used to draw the line. Default is fullscreen 

* `opts` Optional line drawing options. There are no options available at the moment.

#### `public inline void `[`bar`](#class_grafici_1ad1e44aafaecaa44de67c0481fca2377d)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & x,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & y,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & c,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,const `[`PlotBarOpts`](Grafici-Wiki/Api-PlotBarOpts.md#class_plot_bar_opts)` opts)` 

Plot a set of bars on the display.

#### Parameters
* `x` Data source for the x axis 

* `y` Data source for the y axis 

* `c` Data source for the color of the bars. Note that the final color is a function of the color map set via [set_color_map](Grafici-Wiki/Api-set_color_map.md#class_grafici_1aec5fbce89bdecf459cd5ce0c324b1146) and the value from c 

* `window` Optional drawing region used to draw the line. Default is fullscreen 

* `opts` Optional line drawing options. Default is thickness=0.8 and fill_bars=false.

#### `public inline void `[`scatter`](#class_grafici_1a9f66a8dfcc3464b14402ce1d12522e80)`(const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & x,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & y,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & c,const `[`DataSourceNorm`](Grafici-Wiki/Api-DataSourceNorm.md#class_data_source_norm)` & s,const `[`Window`](Grafici-Wiki/Api-Window.md#class_window)` & window,const `[`PlotScatterOpts`](Grafici-Wiki/Api-PlotScatterOpts.md#struct_plot_scatter_opts)` opts)` 

Plot a set of markers on the display.

#### Parameters
* `x` Data source for the x axis 

* `y` Data source for the y axis 

* `c` Data source for the color of the markers. Note that the final color is a function of the color map set via [set_color_map](Grafici-Wiki/Api-set_color_map.md#class_grafici_1aec5fbce89bdecf459cd5ce0c324b1146) and the value from c 

* `s` Data source for the size of the markers. The size is normalized. Hence a size of 1.0 will draw a marker as big as the display. 

* `window` Optional drawing region used to draw the line. Default is fullscreen 

* `opts` Optional scatter option. Default is the string "o", which will draw the marker as a circle. Multiple character can be used to create composite markers, e.g. "xo". All the possible marker shapes are "eps>^*x+o."

