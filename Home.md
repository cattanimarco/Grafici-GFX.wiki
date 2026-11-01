# Grafici-GFX

Grafici-GFX is a plotting library for Arduino displays that implement the Adafruit GFX interface. It draws line, area, bar, scatter, histogram, and polar plots using shared data sources and display windows.

## Current guides

- [Install the library and draw a first plot](https://github.com/cattanimarco/Grafici-GFX/blob/main/README.md)
- [Browse the library examples](https://github.com/cattanimarco/Grafici-GFX/tree/main/examples)
- [Read the architecture, API contracts, and memory guide](https://github.com/cattanimarco/Grafici-GFX/blob/main/CONTRIBUTING.md)
- [See the host tests and image renderer](https://github.com/cattanimarco/Grafici-Test)

## Example

- [Plot the Gartner hype cycle](Gartner-Hype-Cycle): compare milestone data with a spline-interpolated curve.

## Quick start: line from an array

Pass array-backed x and y data to `plot.line()` and use the y values for the line color. [Open the walkthrough](Line-From-Array).

![Line plot generated from array data](https://raw.githubusercontent.com/cattanimarco/Grafici-Test/1e341da549c0d63fc4e085c8c70f27bcb0d16d27/imgs/examples/line_from_array.jpg)

## Library Concepts

A plot combines a `Grafici` object, one or more data sources, a window, and plot options:

```cpp
Grafici plot{gfx};
plot.line(x, y, y, full_screen);
```

The `Grafici` object connects plot calls to an Adafruit GFX display. Sources provide samples; a scalar sample is a `DataNorm`, which keeps its raw value and range. `DataSourceNorm` provides a shared range for scalar sources. Windows map normalized positions to a display area, and plot options control axes and plot style.

- [DataNorm](DataNorm): raw values, normalized positions, and missing samples.
- [DataSourceNorm](DataSourceNorm): scalar source ranges, validity, and indexing.
- [Window and coordinate flow](https://github.com/cattanimarco/Grafici-GFX/blob/main/CONTRIBUTING.md#windows-and-coordinate-flow): subwindows, transformations, and polar projections.

The library and this wiki are maintained separately. Keep these API notes aligned with the current Grafici-GFX source; use Grafici-Test to run host checks and generate documentation pictures.
