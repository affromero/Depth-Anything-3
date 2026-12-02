# Fork changes

- Allow NumPy 2 for integration with the driving benchmark environment.
- Load export dependencies only when their format is requested, so metric
  depth inference does not require unrelated video or COLMAP libraries.
- Declare the `addict` package used by the inference code.
- Load pose alignment only when input camera extrinsics require it.
- Keep inference dependencies in the base install and provide optional export,
  application and development dependencies through the `full` extra.
- Preserve the example notebook's decoded content while normalizing a small
  number of embedded image characters as JSON escapes.

These changes require numerical validation against the upstream inference
path before benchmark results are accepted.
