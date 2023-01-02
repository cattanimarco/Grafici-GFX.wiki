The Grafici library work following few concepts. The easiest way to explain them is to start from the main drawing function

```cpp
Grafici plot{ gfx };
plot.line(x, y, color, full_screen);
```

In these two lines of code we have all the main elements of the Grafici framework
- The `Grafici` object *plot* 
- Three `DataSourceNorm` objects *x*, *y*, and *color* 
- A `Window` object *full_screen* 

## Grafici class

The Grafici class represent the main interface of the library to the user. There is only one constructor for this class

```cpp
public inline Grafici (Adafruit_GFX & gfx)
```

where *gfx* is a display driver implementing the well knwon `Adafruit_GFX` interface for Arduino®. If there is no available display driver for your specific use, it is possible to create your own with minimal effort. An example is provided by [File_GFX.h](https://github.com/cattanimarco/Grafici-Test/blob/master/File_GFX.h) a display driver for the Grafici's unit test suite that dumps the display pixels to a bitmap file.

## DataSourceNorm class

TODO

## Window class

TODO


