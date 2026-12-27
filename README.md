# New transit signals in public TESS data

This repository lists 19 transit signals found in public TESS photometry. 18 are additional periodic signals in stars that already host a known planet or a planet candidate. One is a pair of matching single transits with an unknown period. **All are planet candidates. None is confirmed or validated.** Five had not been presented as candidates anywhere we checked (NASA's TOI list, ExoFOP including its notes, NASA's archive, arXiv, Zenodo, other searchers' public projects and websites, and a web search; last checked 27 December 2026); if an earlier report turns up, we will credit it; fourteen are independent detections of signals reported first by others, who are credited below.

Each signal has a report on Zenodo with the light curves, every test applied, the open questions and predicted transit times.

- [`candidates.csv`](candidates.csv): all parameters of the periodic signals, one row per signal
- [`two_dip_candidates.csv`](two_dip_candidates.csv): candidates with two transits and an unknown period
- [`next_passes.csv`](next_passes.csv): predicted transits to the end of 2028 (UTC, with timing errors)
- [Predictions and pass/fail criteria](https://doi.org/10.5281/zenodo.25397828) for upcoming TESS sectors, published before the observations
- [Project page](https://ennui92.github.io/planet-hunt-site/) for a general audience

## Candidates

| Star | TIC | Period (d) | Mid-transit (BJD TDB) | Depth (ppm) | Radius (R⊕) | Transits | S/N | FPP | SHERLOCK | Main open question | Report |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TOI-1438 | 229650439 | 2.461784 ± 0.000008 | 2459673.7053 ± 0.0020 | 100 ± 11 | 0.88 ± 0.06 | 325 | 9.6 | 0.010 | 4/5 | Listed first by Bayesian Exoplanets (2026), then reported by Doos (2026). Sub-Earth radius, low S/N. | [Zenodo](https://doi.org/10.5281/zenodo.25283175) |
| TOI-876 | 32497972 | 2.142798 ± 0.000003 | 2459892.2899 ± 0.0017 | 318 ± 36 | 1.10 ± 0.09 | 86 | 8.8 | 0.0041 | 5/5 | Posted first by Optimismus (samuyoon, GitHub, 17 Dec 2026), five hours before us; independent detection. Low S/N. Decision rule for TESS Sector 110 published in advance. | [Zenodo](https://doi.org/10.5281/zenodo.25312708) |
| TOI-6640 | 167654347 | 47.514397 ± 0.000091 | 2459688.7991 ± 0.0016 | 1384 ± 130 | 2.84 ± 0.25 | 19 | 10.7 | 0.016 | 1/5 | Listed first by Bayesian Exoplanets (2026). No high-resolution image exists. | [Zenodo](https://doi.org/10.5281/zenodo.25327938) |
| LHS 1815 | 260004324 | 2.473408 ± 0.000002 | 2459686.1262 ± 0.0009 | 89 ± 10 | 0.48 ± 0.05 | 370 | 8.6 | 0.006 | 4/5 | Reported first by Rollo (2026). The two source-position tests disagree. | [Zenodo](https://doi.org/10.5281/zenodo.25294943) |
| TOI-1812 | 207425167 | 2.220575 ± 0.000005 | 2459672.9625 ± 0.0010 | 258 ± 30 | 1.18 ± 0.13 | 164 | 8.8 | 0.014 | 3/5 | Listed first by Bayesian Exoplanets (2026), then reported by Daniel (2026). FPP at the usual validation limit. | [Zenodo](https://doi.org/10.5281/zenodo.25298215) |
| TOI-4171 | 362223355 | 1.311817 ± 0.000005 | 2459673.6939 ± 0.0025 | 482 ± 56 | 1.80 ± 0.18 | 308 | 9.1 | 0.025 | 2/5 | Listed first by Bayesian Exoplanets (2026). FPP above the usual validation limit. | [Zenodo](https://doi.org/10.5281/zenodo.25323672) |
| TOI-4362 | 238164799 | 13.136898 ± 0.000028 | 2459601.5425 ± 0.0020 | 255 ± 24 | 2.86 ± 0.18 | 18 | 10.9 | 0.0004 | SPOC 4/5, QLP 3/5 | Listed first by Bayesian Exoplanets (2026). A close pair of stars 4.2 arcsec away is not excluded as the source; the FPP does not capture this. | [Zenodo](https://doi.org/10.5281/zenodo.25432227) |
| TOI-7333 | 160585062 | 10.885502 ± 0.000036 | 2459676.2286 ± 0.0024 | 575 ± 64 | 1.70 ± 0.19 | 55 | 9.3 | 0.015 | SPOC 4/5, QLP 1/5 | Odd and even depths differ by 2.3 sigma. | [Zenodo](https://doi.org/10.5281/zenodo.25415557) |
| TOI-4998 | 76228620 | 24.524785 ± 0.000042 | 2459929.1310 ± 0.0016 | 1699 ± 135 | 6.52 ± 0.48 | 8 | 13.3 | 0.09 | 2/5 | Listed first by eumemic/exoplanets (2026). High FPP (unresolved companion). The known candidate TOI-4998.01 shows transit-timing variations that this signal alone does not explain. | [Zenodo](https://doi.org/10.5281/zenodo.25394724) |
| TOI-2215 | 425561347 | 14.245140 ± 0.000021 | 2459770.6403 ± 0.0012 | 1168 ± 115 | 2.63 ± 0.25 | 7 | 10.3 | 0.017 | QLP only | Listed first by Bayesian Exoplanets and theosteige (2026). False-alarm probability about 1 in 250. No high-resolution image used. | [Zenodo](https://doi.org/10.5281/zenodo.25400479) |
| TOI-4166 | 389777651 | 2.183188 ± 0.000012 | 2459582.2610 ± 0.0025 | 264 ± 35 | 1.62 ± 0.15 | 114 | 7.6 | 0.025 | SPOC 3/5, QLP 0/4 | Listed first by Bayesian Exoplanets (2026). Lowest S/N of the sample. | [Zenodo](https://doi.org/10.5281/zenodo.25422953) |
| TOI-3268 | 410358456 | 3.641027 ± 0.000010 | 2459754.2555 ± 0.0020 | 708 ± 68 | 3.22 ± 0.29 | 52 | 10.4 | 0.028 | SPOC 4/4 | Listed first by Bayesian Exoplanets (2026). A bound companion (Gaia resolved pair) 1.4 arcsec away is not excluded as the source; grazing transit. | [Zenodo](https://doi.org/10.5281/zenodo.25606879) |
| TOI-1708 | 241173474 | 5.570764 ± 0.000117 | 2459400.2255 ± 0.0044 | 417 ± 50 | 2.97 ± 0.23 | 12 | 8.6 | 0.0023 | QLP 4/4 | 12 transits; odd and even depths differ by 2.4 sigma. Independently re-detected by Lemonnier (2026), two days after our report. | [Zenodo](https://doi.org/10.5281/zenodo.25606899) |
| TOI-5117 | 26469462 | 5.148593 ± 0.000027 | 2459946.9523 ± 0.0029 | 446 ± 44 | 2.64 ± 0.20 | 25 | 10.3 | 0.017 | 0/4 in six runs | Listed first by Bayesian Exoplanets (2026). Not recovered by SHERLOCK; variable host star. | [Zenodo](https://doi.org/10.5281/zenodo.25607641) |
| TOI-6484 | 294394558 | 39.945898 ± 0.000145 | 2459626.9340 ± 0.0043 | 2217 ± 228 | 3.69 ± 0.44 | 6 | 9.8 | 0.10 | QLP 1/4 (vote), SPOC 0/4 | Six transits; no high-resolution image exists. | [Zenodo](https://doi.org/10.5281/zenodo.25610409) |
| HD 101581 | 397362481 | 3.061948 ± 0.000015 | 2460557.2976 ± 0.0021 | 62 ± 7 | 0.55 ± 0.06 | 37 | 8.5 | 0.0021 | SPOC 3/4 | Listed first by Bayesian Exoplanets (2026). False-alarm probability about 1 in 250; odd and even depths differ by 3.0 sigma. TESS Sectors 111-114 will test it. | [Zenodo](https://doi.org/10.5281/zenodo.25607175) |
| TOI-7955 | 147144928 | 7.365497 ± 0.000057 | 2459613.5708 ± 0.0067 | 326 ± 43 | 2.24 ± 0.20 | 7 | 8.1 | 0.067 | SPOC 4/5 (sectors 1, 28) | A Gaia DR4 companion 0.43 arcsec away, 1.3 mag fainter, is not excluded as the source; FPP includes it. Period listed earlier, unclaimed, by eumemic (public test table, 10 Oct 2026). | [Zenodo](https://doi.org/10.5281/zenodo.25672396) |
| TOI-458 | 64071894 | 2.785272 ± 0.000004 | 2459863.4868 ± 0.0018 | 193 ± 24 | 1.16 ± 0.13 | 57 | 8.8 | 0.018 | SPOC 0/4 | Not recovered by SHERLOCK; false-alarm probability about 1 in 250; a neighbour 7.7 arcsec away fits the pixels as well. An independent search (Lemonnier 2026) found the period on its own and rejected it: the dip is not on the star. | [Zenodo](https://doi.org/10.5281/zenodo.25611019) |

S/N is the combined signal-to-noise ratio of our matched-filter search. FPP is the false-positive probability from TRICERATOPS, with a high-resolution image from ExoFOP where one exists. SHERLOCK gives the number of detrended light curves in which that program recovers the period without being told it.

## Candidates with two transits

| Star | Mid-transits (BJD TDB) | Possible periods (d) | Depth (ppm) | Radius (R⊕) | FPP | Main open question | Report |
|---|---|---|---|---|---|---|---|
| TIC 20827517 (T = 11.71) | 2459833.8330 ± 0.0024; 2460582.1272 ± 0.0026 | 748.2942/n, n = 1 to 32; shape favours 23 to 90 d | 5000 ± 500 | 5 to 20 | 0.38 to 0.66 | Reported first by karademir (ExoFOP, 16 Dec 2026). Period unknown; V-shaped transits; no high-resolution image. Gaia DR4 velocities exclude a stellar companion as the transiting body for periods up to about 200 d. | [Zenodo](https://doi.org/10.5281/zenodo.25446293) |

These were found in a search for single transits in 4,390 stars for which Gaia DR4 lists a possible companion from astrometry. Each report lists the transit times for every possible period.

## Method

1. **Sample.** 5,592 stars with a listed planet or candidate. TESS 2-minute (SPOC) light curves, and full-frame-image light curves (TESS-SPOC, QLP) where no 2-minute data exist.
2. **Search.** Known transits are removed. Stellar variability is modelled, and a matched filter is run over periods from 0.5 to 100 days. A separate search for single transits covers longer periods.
3. **Sensitivity.** In a blind test on 100 planet hosts not used in development, the search recovered 86% of injected signals with a signal-to-noise ratio between 7 and 12.
4. **Vetting.** Time-shuffled copies of each light curve (1,000 or more) for the false-alarm probability; consistency by year and between reductions; odd and even transits; momentum dumps; centroid shift and a difference-image fit to the pixels; nearby variable stars; TRICERATOPS; an independent search with SHERLOCK.
5. **Earlier reports.** ExoFOP, the NASA Exoplanet Archive, arXiv, Zenodo and public GitHub repositories are searched for each period and its aliases.

The full description is in the [TOI-1438 report](https://doi.org/10.5281/zenodo.25283175).

## Limitations

- All periodic signals have a signal-to-noise ratio below 15, where the authors of TRICERATOPS consider its probabilities less reliable. A low FPP here is not a validation.
- No candidate has ground-based confirmation or a mass measurement.
- The difference-image test is unreliable for stars brighter than about TESS magnitude 9.5. This is stated in the reports concerned.
- The search for earlier reports can miss records. Corrections are welcome and are published as new versions.

## Earlier reports by others

- **TOI-1438, 2.4618 d:** Doos (2026), [doi:10.5281/zenodo.24980602](https://doi.org/10.5281/zenodo.24980602)
- **LHS 1815, 2.4734 d:** Rollo (2026), [doi:10.5281/zenodo.23288559](https://doi.org/10.5281/zenodo.23288559)
- **TOI-1812, 2.2206 d:** Daniel (2026), [doi:10.5281/zenodo.25210788](https://doi.org/10.5281/zenodo.25210788)
- **TIC 20827517, two dips 748.295 d apart:** karademir (2026), ExoFOP observing notes of 16 and 18 December 2026, [exofop.ipac.caltech.edu/tess/target.php?id=20827517](https://exofop.ipac.caltech.edu/tess/target.php?id=20827517)

Where another public search lists a period in its raw or rejected output without presenting it as a candidate, the report says so and credits it.

## Follow-up

Observations of any predicted transit are useful, including non-detections, and will be credited. TIC 20827517 (5 ppt), TOI-4998, TOI-6640 and TOI-2215 (1.7, 1.4 and 1.2 ppt) have transits deep enough for ground-based photometry of the target itself. For TOI-4362, resolved photometry of the neighbour 4.2 arcsec away during a predicted transit would test the main alternative explanation.

Please open an issue here for questions, corrections or data.

## Author and use of AI

Ermis Zacharopoulos (BSc in Computer Science), independent researcher. The search software, the analysis and the reports were produced with Claude, an AI model by Anthropic, under the author's direction. The author takes responsibility for the content.

## Licence and citation

Data and reports: CC BY 4.0. Please cite the Zenodo record of the signal concerned.

This work uses public data from the TESS mission, obtained from the Mikulski Archive for Space Telescopes (MAST), and the ExoFOP and NASA Exoplanet Archive services. Software: TRICERATOPS (Giacalone et al. 2021), SHERLOCK (Pozuelos et al. 2020), lightkurve, batman, Astropy, NumPy and SciPy.
