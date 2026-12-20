# That dot might be a planet

<a href="https://ennui92.github.io/planet-hunt-site/"><picture><source media="(max-width: 600px)" srcset="assets/hero-phone.png"><img src="assets/hero.png" alt="A star with a small dot crossing it, and the dip in brightness it causes"></picture></a>

**See it move, with the leaderboard: https://ennui92.github.io/planet-hunt-site/**

When a planet passes in front of its star, the star gets a tiny bit dimmer. I look for those dips in NASA's public data, with a PC at home and an AI. I am not an astronomer. I am on a journey fueled by love for space and the curiosity to learn more.

So far that gave **11 possible planets**. I could not find anyone who had claimed eight of them before. **None is confirmed.**

## The leaderboard

From the one I would bet on first to the one I would bet on last. The order is my own judgement and it will change when new data comes in.

1. **TOI-1438** (best bet)<br>
   A bit smaller than Earth, if it is a planet. Reported first by Anton Doos, 8 days earlier.<br>
   Next: **11 May 2027.** TESS should catch it again. Four visits between May and September.

2. **TOI-876** (best bet)<br>
   About the size of Earth, if it is a planet. Nobody had claimed it.<br>
   Next: **Around New Year.** NASA's cleaned-up data from November comes out, with about 11 more dips to check.

3. **TOI-6640** (best bet)<br>
   Almost three Earths wide, if it is a planet. Nobody had claimed it.<br>
   Next: **29 March 2027.** A telescope in South Africa could watch one dip. New Zealand gets a turn on 16 May.

4. **LHS 1815** (decent)<br>
   About half the width of Earth, if it is a planet. Reported first by Jakub Rollo, in October.<br>
   Next: **No date yet.** TESS has no visit planned up to September 2027. Europe's PLATO telescope, due to launch in 2027, should look this way.

5. **TOI-1812** (decent)<br>
   A bit bigger than Earth, if it is a planet. Reported first by Netanel Daniel, 2 days earlier.<br>
   Next: **10 May 2027.** TESS starts a new look at this star, and another in late August.

6. **TOI-4171** (decent)<br>
   Almost two Earths wide, if it is a planet. Nobody had claimed it.<br>
   Next: **Early July 2027.** TESS looks at this star again. The data should be out around September.

7. **TOI-4362** (decent)<br>
   Almost three Earths wide, if it is a planet. Nobody had claimed it. A strong signal, but it could come from two faint stars right next to this one.<br>
   Next: **8 January 2027.** A big telescope in southern Africa could watch a whole dip. Chile gets a turn on 4 February.

8. **TOI-7333** (shaky)<br>
   Almost two Earths wide, if it is a planet. Nobody had claimed it. A coin flip: every second dip looks deeper than the ones between.<br>
   Next: **May 2027.** TESS comes back to this star, with about 11 more dips to check by September.

9. **TOI-4998** (shaky)<br>
   Between Neptune and Saturn, if it is a planet. Nobody had claimed it.<br>
   Next: **27 April 2027.** A telescope in Australia could watch one dip. Chile gets a turn on 22 May.

10. **TOI-2215** (shaky)<br>
    Between two and three Earths wide, if it is a planet. Nobody had claimed it.<br>
    Next: **27 April 2027.** TESS should be watching when a dip is due, at 07:00 UTC.

11. **TOI-4166** (shaky)<br>
    About one and a half Earths wide, if it is a planet. Nobody had claimed it. The weakest one: I give it about 40%.<br>
    Next: **Early July 2027.** TESS looks at this star again, with about 12 more dips to check. The data should be out around September.

## The days that matter

- **Around New Year: TOI-876** (new data). NASA releases the cleaned-up November data. The first real test on this list.
- **8 January: TOI-4362** (ground telescope). A whole dip, visible from southern Africa. Does the bright star fade, or the faint ones next to it?
- **4 February: TOI-4362** (ground telescope). Another whole dip, this time visible from Chile.
- **Mid February: TOI-7060** (space telescope). TESS looks at one more signal. It is not on the leaderboard because one check failed. What should happen is already written down.
- **29 March: TOI-6640** (ground telescope). One dip, visible from South Africa.
- **27 April: TOI-2215 and TOI-4998** (space and ground). TESS should see a dip of the first at 07:00 UTC. Australia can watch a dip of the second at 17:48 UTC.
- **From 10 May: TOI-1438, TOI-1812 and TOI-7333** (space telescope). TESS returns to these stars. The first dip of TOI-1438 is due on 11 May at 18:36 UTC.
- **16 May: TOI-6640** (ground telescope). Another dip, this time visible from New Zealand.
- **22 May: TOI-4998** (ground telescope). A whole dip, visible from Chile.
- **Early July: TOI-4171 and TOI-4166** (space telescope). TESS looks at both again. The May data on TOI-1438 and TOI-1812 should come out around the same time.
- **September: TOI-4171 and TOI-4166** (new data). The July data should come out.

The telescope dates are plans and can move. I will publish the results whether the dips show up or not.

---

# The science

From here on it is for people who want to check the work.

Claude, an AI model by Anthropic, wrote the search program, the analysis and the reports; I gave the directions and I am responsible for the result. Every candidate has a report on Zenodo with its data, every check it went through, what could still be wrong with it, and predicted transit times. They are signals worth a telescope's time, not confirmed planets.

For the next TESS visits, the [predictions and the pass/fail rules](https://doi.org/10.5281/zenodo.25397828) were published before the data.

## All the numbers

Machine-readable: [`candidates.csv`](candidates.csv) (one row per signal: TIC number, period, mid-transit time, depth, duration, radius, sky position, false-positive probability, who reported it first, report link).

What to watch next: [`next_passes.csv`](next_passes.csv) lists every predicted pass of these eleven signals to the end of 2028, soonest first: start, middle and end in UTC, duration, timing error, depth, and where the star is. Only TOI-4998, TOI-6640 and TOI-2215 have dips deep enough (0.17%, 0.14% and 0.12%) for a good ground-based telescope; the others are 0.06% or less and need a telescope in space.

| Star | TIC | Period (d) | Radius (Earth) | False-positive probability | Status | Report |
|---|---|---|---|---|---|---|
| TOI-4362 | 238164799 | 13.136898 | 2.9 | 0.04% with a speckle image, but a faint pair of stars 4 arcsec away is not ruled out; about 55% that it is a planet, by our own judgement | first report | [doi:10.5281/zenodo.25432227](https://doi.org/10.5281/zenodo.25432227) |
| TOI-4166 | 389777651 | 2.183188 | 1.6 | 2.5% with a speckle image; about 40% that it is a planet, by our own judgement | first report | [doi:10.5281/zenodo.25422953](https://doi.org/10.5281/zenodo.25422953) |
| TOI-7333 | 160585062 | 10.88550 | 1.7 | 1.5% with a speckle image; about 50% that it is a planet, by our own judgement | first report | [doi:10.5281/zenodo.25415557](https://doi.org/10.5281/zenodo.25415557) |
| TOI-2215 | 425561347 | 14.24514 | 2.6 | 1.7% (no telescope image used); about 1 in 250 that it is noise | first report | [doi:10.5281/zenodo.25400479](https://doi.org/10.5281/zenodo.25400479) |
| TOI-4998 | 76228620 | 24.52479 | 6.5 | 9% with a speckle image | first report | [doi:10.5281/zenodo.25394724](https://doi.org/10.5281/zenodo.25394724) |
| TOI-6640 | 167654347 | 47.51440 | 2.8 | 1.6% (no high-resolution image exists) | first report | [doi:10.5281/zenodo.25327938](https://doi.org/10.5281/zenodo.25327938) |
| TOI-4171 | 362223355 | 1.311817 | 1.8 | 2.5% with a speckle image | first report | [doi:10.5281/zenodo.25323672](https://doi.org/10.5281/zenodo.25323672) |
| TOI-876 | 32497972 | 2.142798 | 1.1 | 0.4% with a speckle image | first report | [doi:10.5281/zenodo.25312708](https://doi.org/10.5281/zenodo.25312708) |
| TOI-1812 | 207425167 | 2.220575 | 1.2 | 1.4% with a speckle image | independent detection, first reported by Daniel (2026) | [doi:10.5281/zenodo.25298215](https://doi.org/10.5281/zenodo.25298215) |
| LHS 1815 | 260004324 | 2.473408 | 0.5 | 0.6% with a speckle image | independent detection, first reported by Rollo (2026) | [doi:10.5281/zenodo.25294943](https://doi.org/10.5281/zenodo.25294943) |
| TOI-1438 | 229650439 | 2.461784 | 0.9 | 1.0% with speckle images | independent detection, first reported by Doos (2026) | [doi:10.5281/zenodo.25283175](https://doi.org/10.5281/zenodo.25283175) |

All eleven are extra signals on stars that already have a known planet or candidate. "First report" means that, as far as we could find, nobody had presented the signal as a candidate before. Where another public search had seen the period in its raw or rejected output, the report says so and credits it.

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
