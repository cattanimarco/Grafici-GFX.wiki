# DataSourceNorm

`DataSourceNorm` is the base class for scalar sources consumed by Grafici plotters. It extends `DataSource<DataNorm>` with one shared `Range<float>`, so samples from the same source use a consistent scale. `DataArray`, `DataParametric`, `DataResize`, and `DataSelect` are derived sources.

```cpp
const int readings[] = {-10, -5, 0, 5, 10};
DataArray<int> source{readings, 5};

source.valid();       // true
source.size();        // 5
source.range().low;   // -10
source.range().high;  // 10
source[1].raw();      // -5
source[1].norm();     // 0.25
```

`valid()` means that the source is nonempty and its shared range is valid. Individual samples can still be missing, so check `DataNorm::valid()` before consuming a sample. A valid range can also be supplied explicitly when the scale should remain fixed.

`DataArray` borrows its input array instead of copying it. With an inferred range, it scans the array at construction; later edits to the array do not update that range. Keep the array alive while the source is in use.

`min_data_source_size()` returns the shortest size among one or more sources. Plotters use it to avoid reading beyond a shorter input when combining x, y, color, or marker-size sources. See [DataNorm](DataNorm) for the raw and normalized values stored by each sample.
