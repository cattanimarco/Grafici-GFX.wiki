# Plot the Gartner hype cycle

A hype cycle can be sketched with six milestones: the initial trigger, a peak of expectations, a trough, a recovery, and a steady plateau. Grafici can draw the milestones directly and use `DataSpline` to interpolate a smoother curve between them.

```cpp
void draw_hype_cycle(Grafici &plot) {
  const int milestones[] = {0, 100, 20, 50, 60, 60};
  DataArrayXY<int> samples(milestones, 6);
  const auto sample_x = samples.x();
  const auto sample_y = samples.y();
  DataSpline<48> curve(sample_x, sample_y);
  const auto x = curve.x();
  const auto y = curve.y();

  plot.clear_screen();
  plot.set_color_map(parula);
  auto left = full_screen.sub_window({0.04f, 0.48f}, {0.08f, 0.92f});
  auto right = full_screen.sub_window({0.54f, 0.98f}, {0.08f, 0.92f});
  auto opts = plot_options.set_axis(2, 5, gunpowder);
  plot.line(sample_x, sample_y, sample_y, left, opts);
  plot.line(x, y, y, right, opts);
}
```

![The six Gartner hype-cycle milestones and their spline interpolation](https://raw.githubusercontent.com/cattanimarco/Grafici-Test/d46495439394908570d4ca1df2ae1316bee40c09/imgs/guides/hype_cycle.png)

The left panel connects the six values directly. The right panel draws 48 samples from a spline built from the same points. The image is generated from the marked example in [Grafici-GFX's contributor guide](https://github.com/cattanimarco/Grafici-GFX/blob/main/CONTRIBUTING.md#sources-and-composition); that guide also explains the source lifetimes required by the spline.

The local Grafici-Test renderer regenerates this image from the current library checkout. The published image link is pinned to a Grafici-Test commit so the illustration remains stable if a later render changes.
