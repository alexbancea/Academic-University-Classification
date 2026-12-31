# Data source and verification

Original: [CMU StatLib usnews.data](http://lib.stat.cmu.edu/datasets/colleges/usnews.data),
from the 1995 U.S. News college dataset used in the ASA Data Analysis Exposition.

Recovered on 2026-12-31 from the **2021-04-21 14:54:48 UTC**
[Internet Archive snapshot](https://web.archive.org/web/20210421145448id_/http://lib.stat.cmu.edu/datasets/colleges/usnews.data).
The original server was unreachable. The archive CDX digest
`PEJOBJNBHII76LQIPEK2HSYXXY4A6SUJ` matches the downloaded file's Base32 SHA-1.

For an authorized copy, save the archived payload without modification to
`data/usnews.data`. The source-recovery command is shown for reproducibility;
it is not a grant of permission:

```r
download.file(
  "https://web.archive.org/web/20210421145448id_/http://lib.stat.cmu.edu/datasets/colleges/usnews.data",
  "data/usnews.data", mode = "wb")
```

SHA-256:

```text
ec5d15f55ac9c06ec4d3a7a5b471b78408100276f6b6d76b01af1c99dc4a5e07
```

This is a headerless, 35-field CSV with 1,302 schools in original order and `*`
for missing values. The historical default-header import loses the first school
(Alaska Pacific University, FICE 1061), leaving 1,301 rows. The corrected import
retains it. Do not substitute the processed 777-row ISLR `College` dataset.

## Checks against the saved notebook

| Check under original import | Recovered result |
| --- | --- |
| First six visible observations | FICE 1063, 1065, 11462, 1002, 1003, 1004; all 120 visible raw values match |
| Engineered preview | Displayed standardized scores, quartiles/ranges and ratios match rounding |
| Missing average SAT or ACT / both | 814 / 297 |
| Missing ACT or verbal-SAT first quartile / both | 861 / 308 |
| Missing top-10% / top-25% measures | 235 / 202 |
| Average SAT/ACT correlation | 0.9075695 |
| First / third quartile SAT/ACT correlation | 0.9257719 / 0.8887760 |
| Original full eligible cohort | 675 × 41; split 540/135 |
| Original reduced eligible cohort | 869 × 41; split 695/174, now established by execution |
| OOB searches, errors, importance | Both vectors, both reported errors and all 56 matrix entries match saved precision |

The notebook does not contain a checksum of its original download; this recovery
is an exact archive payload with agreement on all available saved checks, not
proof of byte identity to an unavailable coursework-era local file.

An [OpenML candidate](https://api.openml.org/data/v1/download/52650/colleges_usnews.arff)
was also retrieved but not used: its names, missing markers and some numerical
formatting differ (for example, student/faculty ratios are scaled by ten).

## Redistribution status

The [original archived CMU documentation](https://web.archive.org/web/20210421145448id_/http://lib.stat.cmu.edu/datasets/colleges/usnews.doc)
was retrieved and checked on 2026-12-31. It identifies U.S. News copyright and
limits copying to analysis connected with the ASA's 1995 Data Analysis Exposition.
It does **not** provide a general open-data license or permission to redistribute
the file on GitHub. Archive or OpenML availability does not establish such rights.

**No general redistribution permission has been established.** Raw data,
converted copies and the downloaded source documentation are excluded from the
recommended commit. This repository supplies analysis code, aggregate figures,
source links and checksums; it does not license the source data. Obtain permission
from the relevant rights holder for uses outside the stated terms.

