# Decisions & Engineering Notes (Working Draft — Rewrite in Your Own Words Before Submitting)

> **Note:** Per the assignment rules, review, verify, and rewrite this document in your own words (maximum 1.5 pages) so you can defend every decision in your interview.

## 1. The Visit
Send the volunteer technician to **S07 (Riverbend Farm)** for the 1-hour visit.
- **Why S07:** On 26 March, a volunteer replaced cracked anemometer cups with a different-brand sensor plugged into the same port. Since `2025-03-26 18:20 UTC`, S07's wind speed dropped from `1.14x` of comparable valley peers to `0.29x` (~3.7x too low), while still correlating with neighboring stations (`r ≈ 0.50`). Unlike S06's clock offset or S02's pressure offset, S07's wind speed **cannot be corrected in software** without knowing the new sensor's pulse-per-revolution constant.
- **What to check first:** Inspect the replacement anemometer's make/model, wiring, and pulse-per-revolution specification, and check for mechanical friction in the cups.
- **1-hour plan:** (0–15 min) Identify sensor model and logger port configuration; (15–35 min) Compare 10-minute logger readings against a handheld reference anemometer; (35–50 min) Program the correct calibration multiplier in the logger or reinstall a standard network-matched anemometer; (50–60 min) Verify one full 10-minute logged interval matches the reference and record the change.
- **Why not the second-best station (S06):** S06 (South Hills Fire Station) has a 6-hour logger clock offset (`UTC-6` after a battery reboot), which is **100% recoverable in software** using the valid GPS RMC timestamps—and a local volunteer can fix the timezone setting over the phone without using the specialist technician's hour.

## 2. Least Certain Call
The decision in `flags.csv` with the highest uncertainty is **`S04` `temp_c` (`2025-03-20 00:00` to `2025-04-11 23:50`, `exclude`)**—flagging a `+1.64 °C` daytime-only warm bias.
- **Evidence for excluding:** After the garden committee painted the fence and shield post white on 15 March, S04's daytime (`GHI > 200 W/m²`) temperature relative to peers rose by `+1.4 to +1.6 °C` and became positively correlated with `GHI`, while nighttime (`GHI = 0`) temperature difference stayed within `0.02–0.3 °C` of pre-painting levels—consistent with upward shortwave reflection into the passive radiation shield.
- **Evidence against excluding (keeping):** The statistical change-point landed on 20 March rather than 15 March, and a `~1.5 °C` daytime shift is small enough that local spring microclimate changes (soil drying, sheltered garden warming) could contribute.
- **Single observation to settle it:** Place a calibrated reference temperature sensor in an un-reflected radiation shield 2 meters away from the painted fence/post for 24 hours of sunny weather and compare daytime vs. nighttime differences.

## 3. Where the AI Was Wrong (Genuine Session Examples)
1. **Sorting GPS fixes by `logger_ts` (`time_checks.py`):** The initial AI-generated code sorted `$GPRMC` fixes by `f.logger_ts` before scanning for clock-offset runs. On S06, where the logger clock jumped backward by 6 hours on reboot, sorting by `logger_ts` interleaved post-reboot fixes (`11:00–16:00` logger = `17:00–22:00` UTC) with pre-reboot fixes (`11:00–16:00` UTC). This caused `flags.csv` to miss the first 6 hours of the offset (`16:10–22:00` UTC) and emit 36 false conflicting-duplicate flags. Caught by inspecting `flags.csv` and printing S06's raw RMC sequence in file order.
2. **Over-eager maintenance correlation (`maintenance.py`) & uncalibrated metadata overwrite (`gps_parser.py`):** An earlier draft attached any maintenance log date within `±2` days of a flag's span regardless of channel—wrongly linking S04's 2 April rain-gauge cleaning to its temperature bias flag—and automatically recommended overwriting `stations.csv` for S05's 20.45 km GPS mismatch without confirming whether `stations.csv` had a copy-paste typo (S05's GPS latitude `39.7540` matches S04's latitude). Both were caught by auditing `flags.csv` line by line.

## 4. Next Year — Scaling Unattended to 500 Stations
- **What changes:** Replace all-pairs cross-station comparisons ($O(N^2)$) with $k$-nearest geographic/elevation neighbor comparisons ($k=5$–$8$, $O(N)$), run checks incrementally on daily batches with persistent state, and aggregate flags into a severity-ranked triage queue (Priority 1: active hardware/calibration failures and clock offsets; Priority 2: intermittent spikes/flatlines; Priority 3: metadata mismatches).
- **What to drop:** Drop sensitive uncalibrated change-point flags on small daytime temperature drifts (`< 2 °C`) unless corroborated by maintenance logs or multi-neighbor consensus, as 500 stations across diverse microclimates will generate too many false positives.
- **What to never automate:** Never auto-delete raw data, never auto-apply guessed sensor calibration multipliers (like S07's anemometer), and never overwrite station coordinates (`stations.csv`) without human verification.

## 5. Solar Noon at S04 on 20 March 2025 (By Hand — Reproduce Yourself)
- From `stations.csv`, S04's longitude is **$-105.146°$ ($105.146°\text{ W}$)**.
- Earth rotates $360° / 24\text{ h} = 15°/\text{h}$ ($4\text{ min/deg}$). Mean solar noon lag behind UTC ($0°$) is:
  $$105.146° / 15°/\text{h} = 7.0097\text{ h} \approx 7\text{ h } 01\text{ min} \implies \mathbf{19:01\text{ UTC}}$$
- On 20 March (vernal equinox), the Equation of Time is roughly **$-7.5\text{ min}$** (the Sun runs ~7.5 minutes slow relative to mean solar time), so apparent solar noon is:
  $$19:01 + 7.5\text{ min} \approx \mathbf{19:08\text{–}19:09\text{ UTC}}$$
- **Why this is useful:** Comparing the observed peak of `ghi_wm2` against expected solar noon (`~19:08 UTC`) provides an independent, GPS-free sanity check for logger clock shifts (e.g., S06's `-6 h` clock error shifts peak sunlight to `~13:08` logger time).
