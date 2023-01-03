## Install Library
Download the Grafici library via Arduino IDE. This should download also the Adafruit_GFX library.
- `Sketch` > `Include Library` > `Manage Libraries` (`SHIFT + CMD + I`)
- Search for `Grafici`
- Select `Grafici-GFX` and click `Install`, `Install all`

## Run an Example
Open the _simple plot_ example
 - `File` > `Examples` > `Grafici-GFX` > `line_from_array`

If you are not using a standard Adafruit TFT shield, change the lines below to match your configuration

``` cpp
#include Adafruit_ILI9341.h
Adafruit_ILI9341 tft = Adafruit_ILI9341(10, 9);
```

Compile and upload the code to your Arduino
- `Edit` > `Upload` (`CMD + U`)

The Arduino's display should show the following

![line_from_array image](https://raw.githubusercontent.com/cattanimarco/Grafici-Test/master/imgs/examples/line_from_array.bmp)
