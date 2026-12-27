# Sony A7 IV As Shot white balance

28 distinct white balance vectors from 28 Sony ILCE-7M4 ARW photos. Use them to test channel order, gain normalization and camera-neutral conversion without distributing any photographs.

[CSV](as-shot.csv) · [JSON](as-shot.json) · [CC0 1.0](LICENSE)

## A worked example

For `wb01`, the Sony RGGB levels are `[1525, 1024, 1024, 2705]`. Both green levels are 1024.

| Quantity | Red | Green | Blue |
| --- | ---: | ---: | ---: |
| Gain relative to green | 1.4892578125 | 1 | 2.6416015625 |
| Camera neutral relative to green | 0.6714754098360656 | 1 | 0.3785582255083179 |

Multiply each gain by its matching neutral value. All three products should be 1 within floating-point tolerance. For a stronger check, calculate each neutral directly from the integer levels and compare with the supplied values. A round trip alone can miss a channel swap.

## Fields

Both files contain the same records. JSON is an array of objects. CSV has a header and uses decimal points.

| Field | Meaning |
| --- | --- |
| `id` | Stable sample ID in this release, sorted by ascending red level |
| `model` | Camera model read from the file |
| `r, g1, g2, b` | Integer levels in Sony `WB_RGGBLevels` order |
| `gain_r, gain_g, gain_b` | RGB multipliers normalized to green, computed as `[r/g1, 1, b/g1]` |
| `neutral_r, neutral_g, neutral_b` | Camera-space neutral, computed as `[g1/r, 1, g1/b]` |

Both greens match in every sample. The channel labels describe the metadata order. They do not specify the location of a pixel in the sensor mosaic. When using an API that returns RGBG, move its blue value to the last position before comparing with RGGB.

## Using the samples

- For a regression test, read the four integer fields as inputs and compare your normalized gain and neutral vectors against the six derived fields. Suggested absolute tolerance is `1e-6` for 32-bit floats or `1e-12` for 64-bit floats.
- For an As Shot Kelvin and tint conversion, pass the neutral vector to your own camera model. Check for finite results and consistency when you rescale the input levels by a common positive factor.
- Nine samples have a higher blue than red gain. The other 19 have a higher red than blue gain. Include both groups in tests.

The data covers one camera body. It contains no measured illuminant temperatures, tint targets, colour profiles or rendered images. It cannot establish the accuracy of a Kelvin reading, exercise an ARW decoder on its own or establish colour fidelity.

## Source and reuse

Dataset v1.0 was prepared from the contributor's own Sony A7 IV captures. ExifTool 13.69 read the camera model and the Sony SR2SubIFD white balance tag directly from each original ARW. All 28 readings matched an independent extraction using rawpy 0.28.0 with LibRaw 0.22.2 after channel reordering. The derived fields use only the arithmetic above. Sample IDs replace filenames. No capture dates, locations, camera serial numbers, photo hashes or image data are included.

The contributor dedicates this dataset and its documentation to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). See [LICENSE](LICENSE). The source photographs are excluded from this dedication.
