# cerebroViz+C

**cerebroViz+C** (R package name: `cerebroVizC`) is an incremental extension of
[**cerebroViz**](https://github.com/ethanbahl/cerebroViz) by Ethan Bahl, Tanner Koomar and Jacob J. Michaelson
(University of Iowa). The "+C" stands for **coronal**: it adds a coronal brain section to the two diagrams of
the original package (lateral and midsagittal views) and keeps everything else as it was.

All of the original design, code, SVG artwork, region definitions and documentation are the work of the
cerebroViz authors. This fork only adds the changes listed under [What is new](#what-is-new). It is not
affiliated with or endorsed by the original authors.

<p align="center">
  <img src="man/figures/coronal_example.png" width="45%" alt="Coronal view colored by example pathology scores">
  <img src="man/figures/slice_example.png" width="45%" alt="Midsagittal view from original cerebroViz">
</p>

## Citation

If you use cerebroViz+C, please cite the original cerebroViz paper:

> Bahl E, Koomar T, Michaelson JJ (2017). cerebroViz: an R package for anatomical visualization of
> spatiotemporal brain data. *Bioinformatics* 33(5):762–763.
> [doi:10.1093/bioinformatics/btw726](https://doi.org/10.1093/bioinformatics/btw726)

In R: `citation("cerebroVizC")`. If you use the coronal view specifically, please also mention this repository.

## What is new

Compared with cerebroViz 1.0 (last code change June 2018):

- **Coronal view.** A new SVG diagram, `inst/extdata/svg/brain_coronal.svg`: one hemisphere (lateral on the left,
  midline on the right) at the level of the subthalamic nucleus and substantia nigra. It was traced from a coronal
  brain-slab teaching model and then refined by hand in Inkscape. Regions shown: M1C, S1C, CNG, STC, ITC, HIP,
  CAU, PUT, THA, HTH, SN, and the parent regions FL, PL, TL and STR (a value given for a parent
  region covers its subregions, as in the original views). The claustrum is drawn but has no region code.
  AMY, PON, MED and BS are not drawn in this view.
- **New region codes** (coronal view only): `GPe` and `GPi` (external and internal globus pallidus), the parent `GP`
  covering both, `STN` (subthalamic nucleus) and `INS` (insula). They are listed in `data(regionMap)`.
- **`views` argument** to choose which diagrams to write: any of `"outer"`, `"slice"`, `"coronal"` (default: all three).
- `cerebroViz()` now **returns** (invisibly) the paths of the SVG files it wrote.
- **Works on R ≥ 4.0.** The original errors with "the condition has length > 1" because a matrix now has class
  `c("matrix", "array")`.
- No crash when the median absolute deviation of the data is 0 (e.g. scores `0, 0, 0, 1, 3`, or a single value),
  which is common with ordinal pathology scores.
- Housekeeping so `R CMD check` passes: declared `stats`/`grDevices` imports, fixed help examples and argument docs.

The main function is still called `cerebroViz()`, so existing scripts only need `library(cerebroVizC)`.
See [NEWS.md](NEWS.md) for details.

## Installation

```r
install.packages("XML")
# from GitHub
remotes::install_github("<your-github-user>/cerebroVizC")
# or from a source tarball
install.packages("cerebroVizC_1.1.0.tar.gz", repos = NULL, type = "source")
```

## Usage

Input is a numeric matrix: one row per brain region, named with the cerebroViz region code, and one column per
sample, case or time point. Regions that are left out, or `NA`, are drawn as missing.

A CSV such as

```
region,case1,case2
HIP,3,2
AMY,2.5,1
ITC,2,0
THA,0.5,
SN,2,3
```

can be drawn with

```r
library(cerebroVizC)
m <- as.matrix(read.csv("scores.csv", row.names = 1))
files <- cerebroViz(m, filePrefix = "out/patho", timePoint = 1:2,
                    views = c("outer", "slice", "coronal"),
                    palette = c("white", "orange", "darkred"),
                    naHatch = TRUE, regLabel = TRUE)
files
#> "out/patho_outer_1.svg" "out/patho_slice_1.svg" "out/patho_coronal_1.svg" ...
```

`data(regionMap)` lists the 35 region codes (30 original + 5 new) and their BrainSpan, GTEx and Roadmap names; `customNames` maps your own
names to them. The original tutorial (`vignette("intro_cerebroViz", package = "cerebroVizC")` and
<http://ethanbahl.github.io/cerebroViz/>) applies unchanged.

### Regions per view

| View | Regions |
|---|---|
| `outer` (lateral) | from original cerebroViz |
| `slice` (midsagittal) | from original cerebroViz |
| `coronal` (new) | M1C, S1C, CNG, STC, ITC, HIP, CAU, PUT, THA, HTH, SN, GPe, GPi, STN, INS; parents FL, PL, TL, STR, GP |

## Editing the coronal drawing

The SVG can be edited directly (Inkscape: save as Plain SVG; Illustrator: Object IDs = Layer Names). Keep these ids:
the region groups (`M1C`, `S1C`, ... as listed above; colour is set on the `<g>`, so shapes inside it must not have
their own fill), the parent overlays (`FL`, `PL`, `TL`, `STR`, `GP`; each should hold copies of its subregions' paths), the labels `<CODE>_label` / `<CODE>_line` with
class `<CODE>_lab`, the `<PARENT>_children` label groups, `brainBackground`, `brainOutline`, `svgBackground`,
`hatch00`, `gradient`, the legend elements and `labelText`.

The first version of the current drawing was produced from a photo of a brain-slab model by
`data-raw/segment_model_photo.py` (colour segmentation, OpenCV) and `data-raw/generate_coronal.py` (shapes and region
assignment, shapely), then edited by hand in Inkscape. The scripts are kept for reference; re-running them would
overwrite the hand edits.

## License

GPL (≥ 3), the same license as the original cerebroViz. See [LICENSE](LICENSE).
The git history of the original repository is preserved in this repository.

## Authors

- Original cerebroViz: Ethan Bahl, Tanner Koomar, Jacob J. Michaelson; contributions from Leo Brueggeman.
- cerebroViz+C additions: Diego Sepulveda-Falla withe the assistance of Claude AI.
