The Grafici library work following few concepts. The easiest way to explain them is to start from the main drawing functions

```cpp
Grafici plot{ gfx };
plot.line(x, y, color, full_screen);
```

In these two lines of code we have all the main elements of the Grafici library
- The `Grafici` object *plot* 
- Three `DataSourceNorm` objects *x*, *y*, and *color* 
- A `Window` object *full_screen* 

## Grafici class

The Grafici class represents the main interface of the library to the user. There is only one constructor for this class

```cpp
public inline Grafici (Adafruit_GFX & gfx)
```

where *gfx* is a display driver implementing the well knwon `Adafruit_GFX` interface (for Arduino®). If there is no available display driver for your specific use, it is possible to create your own driver with minimal effort. As an example, [File_GFX.h](https://github.com/cattanimarco/Grafici-Test/blob/master/File_GFX.h) is a simple display driver for the Grafici's unit test suite that dumps the display pixels to a bitmap file.

## DataSourceNorm classes

A `DataSourceNorm` class represent a source of data for plotting. The main characteristics of `DataSourceNorm` classes are
- The size of `DataSourceNorm` can be queried via `DataSourceNorm::size()` 
- The elements of a `DataSourceNorm` can be obtained with the `[]` operator
- The data type returned by `DataSourceNorm` is `DataNorm`, a class representing a normalized number, i.e. a floating point between 0.0 and 1.0

**NOTE**: Internally, the Grafici library handles all data as normalized numbers. It is possible to access the original value of a normalize number via `DataNorm::raw()`

## Window class

TODO