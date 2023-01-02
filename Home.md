# Grafici GFX
Grafici GFX is a data plotting library for Adafruit GFX graphic libraries. 
This modular library allows you to easily manage and plot data on any arduino display/lcd supporting the Adafruit GFX library.
- A brief explanation of how Grafici works can be found in the [framework](#framework) section
- More detailed information can be fount in the api documentation section

## Quickstart

Download the Grafici library via Arduino IDE. This should download also the Adafruit_GFX library.
- `Sketch > Include Library > Manage Libraries` or `SHIFT + CMD + I`
- Search for "Grafici"
- Select `Grafici-GFX` and click `Install`, `Install all`

Open the _simple plot_ example
 - `File > Examples > Grafici-GFX > line_and_histogram`

If you are not using a standard Adafruit TFT shield, change the lines below to match your configuration
- `#include Adafruit_ILI9341.h` 
- `Adafruit_ILI9341 tft = Adafruit_ILI9341(10, 9);`

Compile and upload the code to your Arduino
- `Edit > Upload` or `CMD + U`

The Arduino's display should show the following

![line_and_histogram image](https://raw.githubusercontent.com/cattanimarco/Grafici-Test/master/imgs/examples/line_and_histogram.bmp)

## Framework

The Grafici library work following few concepts. The easiest way to explain them is to start from the main drawing function

```cpp
Grafici plot{ gfx };
plot.line(x, y, color, full_screen);
```

In these two lines of code we have all the main elements of the Grafici framework
- The `Grafici` object *plot* 
- Three `DataSourceNorm` objects *x*, *y*, and *color* 
- A `Window` object *full_screen* 

### Grafici class

The Grafici class represent the main interface of the library to the user. There is only one constructor for this class

```cpp
public inline Grafici (Adafruit_GFX & gfx)
```

where *gfx* is a display driver implementing the well knwon `Adafruit_GFX` interface for Arduino®. If there is no available display driver for your specific use, it is possible to create your own with minimal effort. An example is provided by [File_GFX.h](https://github.com/cattanimarco/Grafici-Test/blob/master/File_GFX.h) a display driver for the Grafici's unit test suite that dumps the display pixels to a bitmap file.

### DataSourceNorm class

TODO

### Window class

TODO



## Documentation
- A brie
* Have a look at the [user documentation](https://github.com/cattanimarco/Grafici-GFX/wiki/Api-Grafici) provided with the library


