# Methods and local execution

Use [README.md](../README.md) to install the environment, download the inputs and
open a notebook. All commands run relative to the fresh results folder printed
by the notebook's Data cell. Repeat from that cell to create a new run.

The short annual notebook contains 46 executable cells: 20 CDO/NCO processing
commands, 20 result queries, and six support/display cells. It exposes the actual
comparison-script source and identifies its three plotted inputs:

| Input | Variable |
|---|---|
| `python/arctic_annual.nc` | `tas_anom` |
| `cdo/annual_anomaly.nc` | `tas` |
| `nco/annual_anomaly.nc` | `tas` |

The reference is independently calculated from the two original files using
monthly climatology and monthly anomalies. It is not a saved ESMValTool product.
The short comparison also validates annual temperatures, the reference mean,
subtraction, year labels, baseline residual and relevant output metadata.

All three notebooks use the fixed teaching interval 1979–2024. Inputs must
contain complete, ordered months, matching model/member/grid/calendar metadata,
and finite temperature values. The input checker rejects incompatible files.
The scenario file extends to 2100, but that does not extend the teaching lesson.

## Averaging choices

- Arctic latitude centres: 65–90°N; all longitudes; grid-cell area weights.
- Each annual mean averages twelve monthly samples equally.
- The reference covers 1981–2010.
- In the complete workflow only, the mean anomaly map uses month-duration
  weighting across 1979–2024.

For complete years and fixed spatial weights, the annual mean of monthly
anomalies equals annual temperature minus the mean of the thirty reference-year
temperatures. This shortcut must be reconsidered for missing months, varying
masks or changed weights.

CDO uses `fldmean,weights=true` to weight each grid cell by area. On this regular
grid with constant latitude and longitude spacing, the spherical area between
latitude boundaries is proportional to the cosine of the cell-centre latitude.
NCO and Python use these cosine weights, converting degrees to radians first.
CDO computes areas from cell corners using spherical triangles, so small
differences are expected. Use actual cell areas for irregular grids.

The optional synthetic test uses 5° spacing in both directions. The original
10° longitude spacing led to a 0.00056 °C difference in the reference temperature
between the two geometric methods. The 5° grid keeps this test within the
existing 0.0003 °C tolerance. The ACCESS-CM2 input grid is unchanged.

## Notebook and terminal syntax

The notebook registers the names `cdo`, `ncks`, `ncra` and the other NCO tools
with IPython. They execute their visible command strings directly without shell
expansion. Run the Data cell before these commands. Use the same command text
in a terminal, as in [SEMINAR_COMMANDS.md](SEMINAR_COMMANDS.md).

`-b F64` and `double(tas)` retain precision. `-C` limits queries to the requested
variables. In `ncra --mro -C -v tas,time -d time,,,12,12`, `--mro` produces multiple
output records: start a group every twelve records and average twelve records
per group. The inputs start in January and contain complete years.

CDO's `Filling up stream2 ... by copying the first timestep` message means the
single reference value is reused for each annual record; it is expected.
`ncatted` changes descriptions and links in metadata, not the numeric anomaly.

## Verification scope

The area-weighted short lesson and both full workflows were tested on real
ACCESS-CM2 inputs. The largest differences in the 46 annual anomalies in the short
lesson were 9.19e-6 °C (CDO) and 1.16e-13 °C (NCO). These are numerical agreement
checks against the independent Python calculation, not an ESMValTool execution.
The [Binder links](../README.md#start-here) open the area-weighted notebooks.

The included checker runs actual notebook cells in IPython without a kernel
socket. It reports that limitation in its JSON receipt. Synthetic mode is an
explicit test option only: set `WORKSHOP_MODE=synthetic` when intentionally
checking software, never as a substitute for the real-data lesson.
