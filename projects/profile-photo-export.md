# Profile Photo Export

**Batch image processing on Windows · PowerShell, .NET System.Drawing**

I wrote a small export tool for a recurring editing job. The same portrait needs a tall crop for one placement and a square crop for another. Applying one center crop to every picture can cut off the subject, and exporting each version by hand makes a later edit tedious.

The script stores an individual crop rectangle for each composition, resizes the selected region with bicubic sampling, and writes two JPEGs per input. That makes it possible to adjust one composition and regenerate the set consistently.

| Output | Dimensions |
| --- | --- |
| Portrait, 4:5 | 2048 × 2560 pixels |
| Square, 1:1 | 2048 × 2048 pixels |

I verified the export with six synthetic inputs. All twelve output images had the expected dimensions.

[All projects](../README.md)
