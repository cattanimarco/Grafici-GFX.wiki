# DataNorm

`DataNorm` is one scalar sample. It stores a raw `float` and the `Range<float>` used to map that value to a normalized position for plotting.

```cpp
DataNorm point{5.0f, {-10.0f, 10.0f}};

point.valid(); // true
point.raw();   // 5.0
point.norm();  // 0.75

point.norm(0.25f); // set from normalized position
point.raw();       // -5.0
```

The two-argument constructor clips a finite raw value to its valid range. If the range is invalid or the raw value is not finite, the sample is invalid. The one-argument constructor uses `[0, 1]` as its range.

Use `DataNorm::invalid()` or the default constructor to represent missing data. Check `valid()` before using a sample: `norm()` returns zero for invalid data as a compatibility fallback, so that result alone does not mean the sample is present. A valid constant range maps its only value to normalized zero. Comparisons with invalid samples return false.

`range()` returns the sample's range. In a scalar source, samples usually share one range; see [DataSourceNorm](DataSourceNorm).
