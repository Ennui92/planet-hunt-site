# Planet hunt: transit candidates found in public NASA TESS data

I search NASA's public TESS light curves for planets nobody has reported. I am not a professional astronomer. Claude, an AI model by Anthropic, wrote the search program, the analysis and the reports; I gave the directions and I am responsible for the result.

Every candidate below has a report on Zenodo with its data, every check it went through, what could still be wrong with it, and predicted transit times. None of them is a confirmed planet. They are signals that passed our tests and are worth a telescope's time.

Project page: **https://ennui92.github.io/planet-hunt-site/**

## Candidates

Machine-readable: [`candidates.csv`](candidates.csv) (one row per signal: TIC number, period, mid-transit time, depth, duration, radius, sky position, false-positive probability, who reported it first, report link).

What to watch next: [`next_passes.csv`](next_passes.csv) lists every predicted pass of these eight signals to the end of 2028, soonest first: start, middle and end in UTC, duration, timing error, depth, and where the star is. Only TOI-4998, TOI-6640 and TOI-2215 have dips deep enough (0.17%, 0.14% and 0.12%) for a good ground-based telescope; the others are 0.05% or less and need a telescope in space.

| Star | TIC | Period (d) | Radius (Earth) | False-positive probability | Status | Report |
|---|---|---|---|---|---|---|
| TOI-2215 | 425561347 | 14.24514 | 2.6 | 1.7% (no telescope image used); about 1 in 250 that it is noise | first report | [doi:10.5281/zenodo.25400479](https://doi.org/10.5281/zenodo.25400479) |
| TOI-4998 | 76228620 | 24.52479 | 6.5 | 9% with a speckle image | first report | [doi:10.5281/zenodo.25394724](https://doi.org/10.5281/zenodo.25394724) |
| TOI-6640 | 167654347 | 47.51440 | 2.8 | 1.6% (no high-resolution image exists) | first report | [doi:10.5281/zenodo.25327938](https://doi.org/10.5281/zenodo.25327938) |
| TOI-4171 | 362223355 | 1.311817 | 1.8 | 2.5% with a speckle image | first report | [doi:10.5281/zenodo.25323672](https://doi.org/10.5281/zenodo.25323672) |
| TOI-876 | 32497972 | 2.142798 | 1.1 | 0.4% with a speckle image | first report | [doi:10.5281/zenodo.25312708](https://doi.org/10.5281/zenodo.25312708) |
| TOI-1812 | 207425167 | 2.220575 | 1.2 | 1.4% with a speckle image | independent detection, first reported by Daniel (2026) | [doi:10.5281/zenodo.25298215](https://doi.org/10.5281/zenodo.25298215) |
| LHS 1815 | 260004324 | 2.473408 | 0.5 | 0.6% with a speckle image | independent detection, first reported by Rollo (2026) | [doi:10.5281/zenodo.25294943](https://doi.org/10.5281/zenodo.25294943) |
| TOI-1438 | 229650439 | 2.461784 | 0.9 | 1.0% with speckle images | independent detection, first reported by Doos (2026) | [doi:10.5281/zenodo.25283175](https://doi.org/10.5281/zenodo.25283175) |

All eight are extra signals on stars that already have a known planet or candidate. "First report" means that, as far as we could find, nobody had presented the signal as a candidate before. Where another public search had seen the period in its raw or rejected output, the report says so and credits it.

The false-positive probabilities come from TRICERATOPS (Giacalone et al. 2021). Astronomers call a planet "validated" below 1.5%, but the tool's authors trust it only for strong signals, and most of ours are faint. Treat every number here as a reason to look, not as a verdict.

## How the search works

1. Download a star's TESS light curves: years of brightness measurements.
2. Hide the dips of the planets and candidates already known.
3. Remove the star's own slow changes.
4. Try every orbit from half a day to 100 days on the graphics card. A separate search looks for single dips and joins them across years, for longer orbits (it found TOI-4998).
5. Grade what comes out, and compute the odds that each signal is something other than a planet.
6. Try to break the survivors: shuffled copies of the data, every year separately, separately processed light curves, the spacecraft's thruster firings, odd against even dips, a fit to the raw pixels to see which star dims, nearby variable stars, high-resolution images on ExoFOP, a second search program (SHERLOCK, Pozuelos et al. 2020), and a search of Zenodo, arXiv, GitHub and NASA's lists for anyone who reported it first.

The full method is in the TOI-1438 report.

## Using this

Reports and data are CC BY 4.0. If you observe one of these stars, a dip at the predicted time or a flat line where one should be are both useful, and I will credit you either way. Open an issue here or write to the address in the reports.

Made from public data of NASA's TESS mission, through the Mikulski Archive for Space Telescopes, ExoFOP and the NASA Exoplanet Archive.

## This repository

One static page (`index.html`, no build step), `candidates.csv` and `next_passes.csv`. The chart on the page is drawn from the report's own data (`folded.csv`). `index.html#t=0.4` freezes the dot 0.4 hours after mid-crossing, which is how `assets/og.png` was made.
