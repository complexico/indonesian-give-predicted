Supplementary materials for “Predicting the ditransitive alternation of
“memberi” ‘give’ in Standard Indonesian with Conditional Inference Trees
and Random Forests”
================
[Gede Primahadi Wijaya Rajeg](https://share.google/7rAsRAt0iW4dAv5U0)
<a itemprop="sameAs" content="https://orcid.org/0000-0002-2047-8621" href="https://orcid.org/0000-0002-2047-8621" target="orcid.widget" rel="noopener noreferrer" style="vertical-align:top;"><img src="https://orcid.org/sites/default/files/images/orcid_16x16.png" style="width:1em;margin-right:.5em;" alt="ORCID iD icon"></a>

<!-- README.md is generated from README.Rmd. Please edit that file -->

<!-- badges: start -->

<a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc/4.0/88x31.png" /></a><br />Materials
inside this repository are licensed under the
<a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">Creative
Commons Attribution-NonCommercial 4.0 International License</a>.<br />
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24834676.svg)](https://doi.org/10.5281/zenodo.24834676)
<!-- badges: end -->

## Overview

This repository branches out from [the
one](https://github.com/gederajeg/berikan/tree/0.0.2) ([Rajeg,
2022](#ref-rajeg2022)) for a related previous study ([Rajeg,
2023](#ref-rajeg2023)) of the GIVE verb in Standard Indonesian. The
commits history from [the previous
repo](https://github.com/gederajeg/berikan/tree/0.0.2) are included
here.

For the current study (accepted for publication in *[Linguistik
Indonesia](https://ojs.linguistik-indonesia.org/index.php/linguistik_indonesia)*),
the paper has been written entirely in R using
[Quarto](https://quarto.org) and the source .qmd file is named
[`give-factor.qmd`](https://github.com/complexico/indonesian-give-predicted/blob/main/give-factor.qmd)
(the [PDF pre-print is available on
*figshare*](https://doi.org/10.6084/m9.figshare.35146330)). That .qmd
file contains the main text of the paper and the R code chunks for
computations.

The relevant data for the current study are available under the
[`excel-data`](https://github.com/complexico/indonesian-give-predicted/tree/main/excel-data),
which were then re-exported into
[`data`](https://github.com/complexico/indonesian-give-predicted/tree/main/data)
as tab-separated plain-text files.

Note that the file named `df_beri.txt` inside `data`, all files inside
[`figs`](https://github.com/complexico/indonesian-give-predicted/tree/main/figs),
the files named `memberi.txt` as well as `memberikan.txt`,
`analysis-code.R`, and `memberi_memberikan_code.R` were used in the
previous study ([Rajeg, 2023](#ref-rajeg2023)).

The associated paper is part of the [Ditransitive Construction in
Standard
Indonesian](https://figshare.com/projects/Ditransitive_Construction_in_Standard_Indonesian/282855)
project.

``` r
devtools::session_info()
#> ─ Session info ───────────────────────────────────────────────────────────────
#>  setting  value
#>  version  R version 4.6.1 (2026-06-24)
#>  os       macOS Golden Gate 27.2.1
#>  system   aarch64, darwin23
#>  ui       X11
#>  language (EN)
#>  collate  en_US.UTF-8
#>  ctype    en_US.UTF-8
#>  tz       Asia/Makassar
#>  date     2026-12-04
#>  pandoc   3.10 @ /Applications/RStudio.app/Contents/Resources/app/quarto/bin/tools/aarch64/ (via rmarkdown)
#>  quarto   1.10.19 @ /Applications/RStudio.app/Contents/Resources/app/quarto/bin/quarto
#> 
#> ─ Packages ───────────────────────────────────────────────────────────────────
#>  ! package     * version date (UTC) lib source
#>  P cachem        1.1.0   2024-05-16 [?] CRAN (R 4.6.0)
#>  P cli           3.6.6   2026-04-09 [?] CRAN (R 4.6.0)
#>  P devtools      2.5.2   2026-04-30 [?] CRAN (R 4.6.0)
#>  P digest        0.6.39  2025-11-19 [?] CRAN (R 4.6.0)
#>  P ellipsis      0.3.3   2026-04-04 [?] CRAN (R 4.6.0)
#>  P evaluate      1.0.5   2025-08-27 [?] CRAN (R 4.6.0)
#>  P fastmap       1.2.0   2024-05-15 [?] CRAN (R 4.6.0)
#>  P fs            2.1.0   2026-04-18 [?] CRAN (R 4.6.0)
#>  P glue          1.8.1   2026-04-17 [?] CRAN (R 4.6.0)
#>  P htmltools     0.5.9   2025-12-04 [?] CRAN (R 4.6.0)
#>  P knitr         1.52    2026-09-06 [?] CRAN (R 4.6.1)
#>  P lifecycle     1.0.5   2026-01-08 [?] CRAN (R 4.6.0)
#>  P magrittr      2.0.5   2026-04-04 [?] CRAN (R 4.6.0)
#>  P memoise       2.0.1   2021-11-26 [?] CRAN (R 4.6.0)
#>  P otel          0.3.0   2026-11-07 [?] RSPM
#>  P pkgbuild      1.4.8   2025-05-26 [?] CRAN (R 4.6.0)
#>  P pkgload       1.5.3   2026-06-15 [?] CRAN (R 4.6.0)
#>  P purrr         1.2.2   2026-04-10 [?] CRAN (R 4.6.0)
#>  P R6            2.6.1   2025-02-15 [?] CRAN (R 4.6.0)
#>    renv          1.3.1   2026-10-06 [1] CRAN (R 4.6.1)
#>  P rlang         1.3.0   2026-07-05 [?] CRAN (R 4.6.1)
#>  P rmarkdown     2.32    2026-09-01 [?] CRAN (R 4.6.1)
#>  P rstudioapi    0.19.0  2026-06-11 [?] CRAN (R 4.6.0)
#>  P sessioninfo   1.2.4   2026-06-04 [?] CRAN (R 4.6.0)
#>  P usethis       3.2.2   2026-09-10 [?] CRAN (R 4.6.1)
#>  P vctrs         0.7.3   2026-04-11 [?] CRAN (R 4.6.0)
#>  P xfun          0.62    2026-10-16 [?] RSPM
#>  P yaml          2.3.12  2025-12-10 [?] CRAN (R 4.6.0)
#> 
#>  [1] /Users/Primahadi/Documents/research/2021 May - BERI/renv/library/macos/R-4.6/aarch64-apple-darwin23
#>  [2] /Users/Primahadi/Library/Caches/org.R-project.R/R/renv/sandbox/macos/R-4.6/aarch64-apple-darwin23/46003b10
#> 
#>  P ── Loaded and on-disk path mismatch.
#> 
#> ──────────────────────────────────────────────────────────────────────────────
```

## References

<div id="refs" class="references csl-bib-body hanging-indent"
data-entry-spacing="0">

<div id="ref-rajeg2022" class="csl-entry">

Rajeg, G. P. W. (2022). *Data <span class="nocase">dan</span> kode
pemrograman R untuk "meninjau kembali pandangan klasik terkait perilaku
konstruksional *memberi* <span class="nocase">vs.</span> *memberikan*:
Suatu kajian <span class="nocase">dari</span> perspektif linguistik
korpus kuantitatif <span class="nocase">dan</span> Gramatika
Konstruksional"*. Open Science Framework (OSF).
<https://doi.org/10.17605/OSF.IO/CE3MR>

</div>

<div id="ref-rajeg2023" class="csl-entry">

Rajeg, G. P. W. (2023). Meninjau kembali pandangan klasik terkait
perilaku konstruksional *memberi* <span class="nocase">vs.</span>
*memberikan*: Suatu kajian dari perspektif linguistik korpus kuantitatif
dan Gramatika Konstruksional. In I. N. Sudipa (Ed.), *Budi Bahasa* (pp.
149–172). Udayana University Press.
<https://doi.org/10.6084/m9.figshare.20380443>

</div>

</div>
