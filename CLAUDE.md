# CLAUDE.md - CloudWatcher K-Factor Optimizer

> **Project Context File for AI-Assisted Development**
> This file contains all relevant knowledge, formulas, physics, and project state for the AAG CloudWatcher K-Factor Optimizer project.

---

## Project Overview

**Purpose**: Interactive tool for optimizing sky temperature correction parameters (K1-K7) for the Lunatico Astronomia AAG CloudWatcher cloud detection system.

**Goal**: Achieve consistent clear-sky detection across all seasons without manual threshold adjustments by mathematically optimizing the polynomial correction model.

**Languages**: 
- Python (scipy/matplotlib) - Full optimization with differential evolution
- JavaScript/HTML - Browser-based interactive simulation

---

## File Structure

```
cloudwatcher-optimizer/
├── CLAUDE.md                              # This file - AI context
├── README.md                              # User documentation
├── cloudwatcher_optimizer                 # Python GUI tool (no file extension; run with `python cloudwatcher_optimizer`)
├── cloudwatcher_optimizer.html            # JavaScript/HTML version (the whole tool in one file)
├── index.html                             # Forwards to cloudwatcher_optimizer.html (entry page for GitHub Pages)
├── .nojekyll                              # GitHub Pages serves the files as they are
├── tasks/                                 # Local notes and sample logs, git-ignored
└── (future: cloudwatcher_optimizer.js)    # Extracted JS module
```

---

## Core Physics

### The Fundamental Problem

The AAG CloudWatcher uses an infrared thermopile sensor (8-15 µm wavelength) to measure effective sky temperature. The naive approach:

```
Tsky = Ts - Ta
```

**fails** because atmospheric IR emission varies non-linearly with temperature due to water vapor content.

### Why Simple Subtraction Doesn't Work

| Ambient Temp | Water Vapor | Atmospheric IR | Clear Sky Ts | Simple Tsky |
|--------------|-------------|----------------|--------------|-------------|
| -5°C (winter) | Low | Low | -30°C | -25°C |
| 10°C (spring) | Medium | Medium | -22°C | -32°C |
| 25°C (summer) | High | High | -10°C | -35°C |

The **10°C drift** in Tsky values means fixed thresholds (-13°C for clear) fail seasonally.

### Atmospheric Physics

1. **Stefan-Boltzmann Law**: Thermal radiation ∝ T⁴
2. **Water Vapor**: Concentration doubles approximately every 10°C
3. **IR Window**: 8-14 µm is partially transparent, but water vapor absorbs/emits
4. **Clear Sky**: Sensor "sees" cold stratosphere (-40 to -60°C)
5. **Clouds**: Sensor "sees" cloud base (near ambient temperature)

---

## The Correction Model (Lunatico)

### Main Formula

```
Td = (K1/100) × (Ta - K2/10) + (K3/100) × exp(K4/1000 × Ta)^(K5/100) + T67

Tsky = Ts - Td
```

### T67 Cold Weather Factor

```javascript
if (Math.abs(K2/10 - Ta) < 1) {
    T67 = Math.sign(K6) * Math.sign(Ta - K2/10) * Math.abs(K2/10 - Ta);
} else {
    T67 = (K6/10) * Math.sign(Ta - K2/10) * (Math.log10(Math.abs(K2/10 - Ta)) + K7/100);
}
```

### Component Breakdown

| Component | Formula | Purpose | Dominant Range |
|-----------|---------|---------|----------------|
| **Linear** | `(K1/100) × (Ta - K2/10)` | Base correction | All temperatures |
| **Exponential** | `(K3/100) × exp(K4/1000 × Ta)^(K5/100)` | High-temp boost | Ta > 20°C |
| **T67** | Logarithmic cold factor | Cold-temp adjustment | Ta < K2/10 |

### K-Factor Ranges and Defaults

| Parameter | Valid Range | Default | Lunatico Rec. | Typical Optimized |
|-----------|-------------|---------|---------------|-------------------|
| K1 | 0-100 | 33 | 33 | 55-70 |
| K2 | -100 to 150 | 0 | 0 | 70-100 |
| K3 | 0-50 | 0 | 8 | 0-5 |
| K4 | 50-200 | 100 | 100 | 50-80 |
| K5 | 50-200 | 100 | 100 | 80-120 |
| K6 | -30 to 30 | 0 | 0 | 15-25 |
| K7 | -30 to 30 | 0 | 0 | -5 to 5 |

---

## IR Temperature Model (Empirical)

### Clear Sky IR Reading Estimation

```python
def get_ir_temperature(Ta, sky_condition='clear', humidity_factor=1.0):
    if sky_condition == 'clear':
        base_delta = 25.0 * (2.0 - humidity_factor)
        humidity_effect = 0.15 * humidity_factor
        delta = base_delta + humidity_effect * Ta
        
        if Ta > 15:
            delta += 0.08 * humidity_factor * (Ta - 15) ** 1.5
        
        Ts = Ta - delta
    # ... other conditions
    return Ts
```

### Sky Condition Approximations

| Condition | Formula | Typical Delta |
|-----------|---------|---------------|
| Clear | `Ta - (25 + 0.15×Ta + nonlinear)` | 25-35°C below Ta |
| Thin Clouds | `Ta - 15 - 0.05×Ta` | 15-20°C below Ta |
| Cloudy | `Ta - 8 - 0.03×Ta` | 8-12°C below Ta |
| Overcast | `Ta - 3` | 3°C below Ta |

### Humidity Factor Guide

| Value | Climate | Effect on Delta |
|-------|---------|-----------------|
| 0.7 | Desert/Dry | Larger delta (clearer readings) |
| 1.0 | Normal | Baseline |
| 1.3 | Humid/Coastal | Smaller delta (warmer readings) |

---

## Optimization Algorithm

### Differential Evolution Settings

```python
bounds = [
    (30, 80),     # K1
    (-100, 150),  # K2
    (0, 30),      # K3
    (50, 200),    # K4
    (80, 150),    # K5
    (-25, 25),    # K6
    (-30, 30),    # K7
]

result = differential_evolution(
    objective_function,
    bounds,
    seed=42,
    maxiter=2000,
    tol=1e-10,
    polish=True,
    popsize=15
)
```

### Objective Function

```python
def objective_function(params, Ta_range, humidity_factor, target_tsky=-18.0):
    # Primary: Minimize variance of clear sky Tsky
    variance = np.var(clear_temps)
    
    # Secondary: Keep mean around target (-18°C, safely below -13°C threshold)
    mean_penalty = (mean_clear - target_tsky) ** 2
    
    # Constraint: No clear sky values above -13°C
    threshold_violations = sum(1 for t in clear_temps if t > -13.0)
    
    # Constraint: Clouds must still be detectable (above -11°C)
    separation_penalty = max(0, -11 - cloudy_mean) ** 2
    
    return variance * 10 + mean_penalty * 0.5 + threshold_violations * 100 + separation_penalty * 10
```

### Performance Metrics

- **Objective function calls**: ~29,000
- **Tsky calculations**: ~5.8 million
- **Typical runtime**: 30-60 seconds
- **Target Tsky std deviation**: < 1.0°C
- **Target Tsky range**: < 3.0°C

---

## Standard Thresholds

| Condition | Threshold | Meaning |
|-----------|-----------|---------|
| Clear | < -13°C | Safe for imaging |
| Cloudy | -13°C to -11°C | Thin clouds, caution |
| Overcast | > -11°C | Close observatory |

These thresholds are designed to work with properly calibrated K-factors.

---

## Climate Presets

```python
CLIMATE_PRESETS = {
    'north_germany':    ClimateProfile("North Germany", -10, 30, 10, 1.0),
    'south_germany':    ClimateProfile("South Germany (Alpine)", -15, 28, 8, 0.95),
    'mediterranean':    ClimateProfile("Mediterranean", 0, 35, 18, 0.9),
    'scandinavia':      ClimateProfile("Scandinavia", -25, 25, 5, 0.85),
    'uk_ireland':       ClimateProfile("UK / Ireland", -5, 28, 12, 1.1),
    'continental_us':   ClimateProfile("Continental US (Midwest)", -20, 35, 12, 0.95),
    'southwest_us':     ClimateProfile("Southwest US (Desert)", -5, 42, 20, 0.7),
    'australia':        ClimateProfile("Australia (Temperate)", 0, 40, 18, 0.85),
    'arabian_gulf':     ClimateProfile("Arabian Gulf (Desert Coast)", 8, 52, 28, 1.2),
    'custom':           ClimateProfile("Custom", -10, 30, 10, 1.0),
}
```

**Slider limits (both versions)**: Min Temp -30 to 10°C, Max Temp 15 to 55°C (was 45°C until v1.3), humidity factor 0.7 to 1.3 in steps of 0.05. A preset must stay inside these limits, otherwise the browser clamps the slider silently.

**Why `arabian_gulf` uses 1.2 although it is a desert**: the air is very dry by day but humid at night (10-95% RH). Fitted with the desert factor 0.7, a humid clear night simulates at -12 to -5°C (false "cloudy"). 1.2 is the lowest factor that keeps simulated clear sky below -13°C even at the humid extreme 1.3 (max -14.2°C); dry periods read colder (-21 to -33°C), cloudy stays above -7.8°C. Result for the preset: K1=30 K2=-53 K3=0 K6=25 K7=30, std 1.58°C, range 5.24°C (not flat -- that is the honest result for this climate). Relaxing the K1 lower bound below 30 was tested and gains almost nothing (std 1.55°C).

---

## Known Limitations

### What the K-Factor Model CAN Compensate

✅ Systematic temperature-dependent drift (water vapor)
✅ Seasonal variations in clear-sky readings
✅ Day/night temperature swings
✅ Altitude effects (via humidity factor)

### What the K-Factor Model CANNOT Compensate

❌ Wind-induced sensor cooling (stochastic)
❌ Dust/smoke particles in atmosphere
❌ Rapid weather changes
❌ Sensor aging/calibration drift
❌ Local obstructions (trees, buildings)
❌ Humidity changes that do not follow temperature (the model has no humidity input; e.g. dry days / humid nights on desert coasts)
❌ Sun-heated sensor housing by day (inflates Ta; Tsky drops by roughly 0.4-0.5°C per °C of over-temperature at K1 of 35-47)

### Wind Problem (From Forum Discussion)

Wind causes two effects:
1. **Direct cooling**: Air flow cools IR sensor's internal ambient temperature sensor
2. **Atmospheric particles**: Dust/smoke carried by wind (unknowable in real-time)

**Suggested workarounds** (not K-factor related):
- Temporal filtering (moving average when windy)
- Voting logic (N consecutive unsafe readings)
- Wind-conditional delays in automation scripts
- Physical shielding of sensor

---

## Code Architecture

### Python Version

```
CloudWatcherOptimizer (class)
├── __init__()
├── run_interactive()      # Launch matplotlib GUI
├── update_climate()       # Slider callback
├── update_kfactors()      # Slider callback
├── update_plots()         # Refresh all 4 plots
├── run_optimization()     # Trigger differential evolution
├── reset_to_defaults()    # Reset sliders
└── save_plot()            # Export PNG

Helper Functions:
├── calculate_T67()        # Cold weather factor
├── calculate_Td()         # Total correction
├── get_ir_temperature()   # IR sensor model
├── calculate_Tsky()       # Final corrected temp
├── objective_function()   # Optimization target
└── optimize_k_factors()   # Run scipy DE
```

### JavaScript Version

```
Functions:
├── calculateT67(Ta, K2, K6, K7)
├── calculateTd(Ta, kFactors)
├── getIRTemperature(Ta, condition, humidity)
├── calculateTsky(Ta, kFactors, condition, humidity)
├── runOptimization()      # Simplified grid search or similar
├── updatePlots()          # Chart.js or similar
└── exportResults()

Log calibration (v1.4):
├── parseSoloKFactors(text)              # "K factors: ..." line of cgiDebugData -> K object or null
├── parseSoloHistory(text)               # cgiHistData lines and/or JSON series -> rows sorted by time, deduplicated, glitches removed
├── parseSeriesDocument(text, out)       # JSON weather series { fields, points } of a logger -> rows (columns found by name)
├── calibrateHumidityFromLog(rows, kf)   # raw IR recovery, night filter, clear-sky edge, 1-parameter fit of the humidity factor
├── fitHumidityFactor(points)            # least-squares scan 0.50-1.60; used for the edge votes and for the final fit
├── binByTemperature(samples)            # 1°C bins of Ta; countNights(times): nights a list of timestamps comes from
├── scoreLog(points, kf)                 # what the Solo would have shown on the logged clear nights with a K-set
├── flatnessVerdict(cur, opt, taMin, taMax) # v1.4.1: status line when OPTIMIZED is not flatter on the log than the current K-set
├── limitAdvice(score, which)            # v1.4.2: status line "standard limits fit" or suggested Clear/Cloudy limits
├── runLogCalibration()                  # CALIBRATE handler: sets K sliders (if debug page pasted) and the humidity slider
└── renderLogStatus()                    # status text, called from updatePlots()
State: logData (last successful calibration), logError, logNote

UI Elements:
├── Climate sliders (min/max temp, humidity)
├── K-factor sliders (K1-K7)
├── Optimize button
├── Results display box
├── "Calibrate From Solo Log" panel (v1.4): paste area, CALIBRATE / Load Files / Clear, status text.
│   Sits on a full-width row of its own (flex-basis 100%) so the three panels above keep their width.
└── 4 canvas plots (plot 1 additionally shows the logged clear-night samples as dots)
```

---

## Log-Based Fitting (step 1 implemented in v1.4 browser version, rest is concept)

**Why**: The optimizer fits K-factors against a *synthetic* clear-sky model (`getIrTemperature` / `get_ir_temperature`), not against the user's sensor. Sites that deviate from that model get K-factors that are flat only in the simulation. Trigger: user report from the Abu Dhabi desert (2026-12, 8-52°C, 10-95% RH) -- sky temperature rises on humid nights and drops about 7°C by day. Fitting against the site's own log removes the model assumption.

### Verified facts about the data (Lunatico manuals, checked 2026-12)

- **Windows software**: optional "User Data File" (.csv, Setup -> Network tab). Content *and column order are user-defined* ("File Structure" menu); written on every reading by default (interval configurable); optional "Debug" content. Humidity and dew point are available since v8.3.1.
- **`aag_sld.dat`** (Boltwood format): one line = last reading only. Fields: date, time, temp scale, wind scale, sky temp, ambient temp, sensor temp, wind, humidity, dew point, heater %, rain flag, wet flag, elapsed time, elapsed days, cloud flag (1 clear / 2 light clouds / 3 very cloudy), wind flag, rain flag, darkness flag (1 dark / 2 dim / 3 daylight), roof close flag, safe flag. No history unless a third party polls it. `aag_json.dat` exists too (fields undocumented).
- **Solo**: `userdata.csv` on a USB stick (appended), `http://aagsolo/cgi-bin/cgiHistData` (up to 48 h), `cgiLastData` (last reading), `cgiGetDataFile?<file>`. Field names are not documented by Lunatico; the layout below was read from a real Solo (CloudWatcher FW 5.89, 2026-12-09):
  - **`cgiLastData`**: `key=value` lines -- `dataGMTTime` (`YYYY/MM/DD HH:MM:SS`), `cwinfo`, `clouds` (corrected sky temp), `cloudsSafe`, `temp` (ambient), `wind`, `windSafe`, `gust`, `rain`, `rainSafe`, `lightmpsas`, `lightSafe`, `switch`, `safe`, `hum`, `humSafe`, `dewp`, **`rawir`** (raw IR sky temp), `abspress`, `relpress`, `pressureSafe`. `wind`/`gust` are `-1` without anemometer. Checked on three readings: `rawir - clouds` equals Td of the active K-factors.
  - **`cgiHistData`**: plain text, pipe-separated, **no header, newest line first**, 1500 lines at a 2-minute interval (= 50 h), GMT. Columns: `1` timestamp `YYYY-MM-DD HH:MM:SS` | `2` ambient temp | `3` `clouds` (corrected sky temp) | `4` rain sensor value | `5` 10-100, probably rain-heater % (unconfirmed) | `6` light in mpsas | `7`,`8` wind and gust (empty without anemometer; `0|0` or e.g. `3|8` with one) | `9` humidity % | `10` dew point | `11` relative pressure. Temperatures have 0.1°C resolution. **No `rawir` column** -> the raw reading must be recovered with the active K-factors (pipeline step 2).
  - Glitch to filter: an isolated sample with `clouds` = `0.0` between normal neighbours (seen once in 1500 lines; the Solo changelog 4.5 mentions this bug).
  - **Formula check against the device**: with K = 100 / -5 / 30 / 59 / 117 / 25 / -30 the Solo reported `rawir - clouds` = 9.96 at `temp` = 7.46; `calculateTd` gives 9.96 (three readings, all within 0.01°C). So the tool's Td including T67 (log10, K7/100) is exactly what the firmware computes. Usable as a unit-test vector.
  - Night filter: `lightmpsas` sits at about 10 by day and at 16.5-19 at night on that unit, so a threshold around 17 separates them.
  - Only 50 h are kept, so a usable log needs repeated fetches merged by timestamp (or a poller on `cgiLastData`, which gives `rawir` directly).
  - On that unit the HTTPS endpoint asks for a password (HTTP Basic) while plain HTTP serves both endpoints openly.
  - **`cgiDebugData`** (linked from the Solo's start page, open over plain HTTP): plain text. Relevant lines: `K factors: 100 -5 30 59 117 25 -30` (the **active K1..K7**, space separated), `Clouds: [ 829] - ... SVal: [ 817]` (raw IR in 1/100°C) followed by `-> adjusted sky temp: [-247]`, `Limits: -1500 -1100 2000 ...` (Clear/Cloudy/Overcast in 1/100°C first), `Switch: Use [1] Wind [25] Light [11] Rain [1800] Clouds [-10] Delay [240] Unknown [0]`, and a header line with serial number and firmware version (private, never copy into tracked files). v1.4 reads the `K factors:` line so the user does not have to type the K-factors.
  - **No CORS**: the Solo (lighttpd) sends no `Access-Control-Allow-Origin` header, also not on a preflight. A web page from another origin (file://, GitHub Pages, the Lunatico copy) therefore cannot read `cgiHistData` with `fetch`; from an https page the request is blocked as mixed content as well. Only a page served by the Solo itself, a local helper script, or a firmware change could read it directly. Hence copy/paste in v1.4.
  - **Config**: the public page reads `/cgi-bin/config.pl` (key=value: title, position, `Clear`/`Cloudy`/`Overcast`, sensor limits, `Sw_Clouds` etc.; contains the site position, so private). It does **not** contain the K-factors and the public page never writes. The page that edits K-factors is in the password-protected HTTPS area; its save request has not been looked at (needs the owner's login). Writing K-factors from this tool is therefore not possible today.
- **Ta used by the correction** = temperature of the RH sensor if installed, otherwise the IR sensor's own temperature (Solo: selectable "Source of ambient temperature").
- **All K = 0** makes the device report the raw IR reading (manual, Appendix 6).
- **Lunatico's own tuning** (Appendix 7) is done by eye on a clear day: downward trend with rising Ta -> more correction (K1 33->38 below 25°C; K3 4-10 with K4=K5=100 above 30°C); horizontal but offset -> K2. No guidance for K6/K7.
- The INDI driver (`indi-aagcloudwatcher-ng`) applies K1-K5 only (no T67).
- Lunatico hosts a copy of this tool at `lunaticoastro.com/aagcw/cloudwatcher_optimizer.html` -- repo changes do not reach it automatically.

### Pipeline

1. **Import** (browser, `FileReader`, the file never leaves the machine): auto-detect delimiter (`,` `;` tab), decimal comma and °C/°F; map columns by header with a manual mapping fallback (the order is user-defined, see above). Required: timestamp, sky temperature, ambient temperature. Optional: humidity, dew point, light/darkness, rain, wind, cloud flag.
2. **Recover the raw IR reading**: if only the corrected sky temperature is logged, invert it exactly with the K-factors that were active while logging: `Ts = Tsky_logged + calculateTd(Ta, K_logged)`. The user enters those K-factors (the K sliders already exist), or -- since v1.4 -- pastes `cgiDebugData`, whose `K factors:` line is read automatically. The K-factors must be constant over the log, or the log is split per K-set. No need to run the device with K=0, so cloud protection stays active.
3. **Keep relevant samples**: night only (darkness flag / light value, else sun altitude from timestamp + coordinates), no rain/wet. Daytime is excluded on purpose: a sun-heated housing distorts Ta and the observatory is closed anyway.
4. **Find the clear-sky curve without labels**: clouds can only make the sky reading *warmer*, so clear sky is the lower envelope of Ts over Ta. Bin by Ta (1-2°C) and take a low quantile (5-10%) of Ts per bin; additionally drop samples with high short-term scatter (passing clouds). Optional override: the user marks known-clear nights.
5. **Fit**: reuse `differentialEvolution` and the structure of `objectiveFunction`, but feed the measured envelope instead of `getIrTemperature(Ta, 'clear', hf)` (make the clear-sky source a parameter: synthetic model or empirical table). Each Ta bin counts once, so frequent temperatures do not dominate. Cloud-separation term: upper quantile of the measured data instead of the synthetic 'cloudy' curve.
6. **Humidity** (the model has no humidity input, so this is diagnosis plus a safe choice, not a fit):
   - Fitting on real night data already absorbs the part of the humidity cycle that follows temperature (cool night = humid) -- exactly what the synthetic model cannot do.
   - Place the *upper* edge of the clear-night band (e.g. 95th percentile of Tsky over clear samples) below the clear limit with a margin, instead of centering the mean on -18°C: "no false alarm on humid clear nights".
   - Show residual Tsky vs. humidity / dew point and state in °C what K-factors cannot remove.
   - Recommend the Clear/Cloudy/Overcast limits from the measured distributions; for such sites this may help more than K-tuning.
   - Beyond the device: a correction that uses Ta *and* dew point cannot be loaded into the CloudWatcher; it would have to live in external safety logic. Out of scope for this tool.
7. **Validate and warn**: fit on some nights, test on others; show the logged Tsky series with old vs. new K-factors and the number of clear samples above the limit before/after. Mark the Ta range covered by data; outside it fall back to the synthetic model and say so.

### First real-data result (Solo in southern Europe, 50 h, December 2026)

Clear throughout (high pressure, 1031-1035 hPa; both nights confirmed as clear by the owner). Ambient 5.4-25.2°C, humidity 34-87%. Active K-factors came from this optimizer at a dry setting (K1=43 K2=113 K3=0 K6=25 K7=19).

- The correction made things *worse* than no correction: raw IR varied by std 1.85°C over the 50 h, the corrected sky temperature by 3.32°C.
- Clear nights read -11.6°C on average (686 of 755 night samples above -13°C), clear days -17.3°C. Same pattern as the Abu Dhabi report: warm at night, cold by day.
- Sky depression `Ta - Ts`: 22.9°C at night (82% RH) vs 30.4°C by day (54% RH). Dew point was *higher* by day, so it is relative, not absolute, humidity that tracks the effect.
- **Humidity factor that makes the synthetic clear curve match the log: 1.15 at night (rms 0.69°C, as good as a free straight line with 0.64°C), 0.92 by day (rms 2.46°C, poor)**. The Mediterranean preset's 0.9 is 5.9°C off at night.
- Re-running the *unchanged* optimizer with 0-35°C and humidity factor 1.15 gives K1=46 K2=46 K3=0 K6=25 K7=20. Applied to the logged raw values: nights -17.8°C mean, std 0.62°C, max -16.0°C (no sample above -15°C); days -21.6°C. Synthetic cloudy curve still reads -3.7 to +5.4°C.
- **Would a humidity input help? Not shown by this log.** Regressing the raw IR on Ta alone leaves a residual of 0.64°C on the night samples; adding relative humidity leaves 0.64°C as well (slope 0.03°C per % RH). But night humidity only spanned 70-86%, so the log cannot answer the question for dry or very humid clear nights. Over day and night together the humidity term gains little too (1.33 -> 1.24°C). Needed before building any humidity-dependent correction: clear nights at clearly different humidity, logged with `rawir` (poll `cgiLastData`).
- Not validated: real clouds (none in the log), summer nights (night range was only 6.5-13.7°C).
- **Limits must move with the K-factors.** That site had hand-tuned limits (Clear < -7, Cloudy < -5, roof switch at -4) to live with the warm night readings. The new K-set shifts every night reading by -6.2°C (between -4.0 and -6.6°C depending on Ta). Same sensitivity as before therefore needs about Clear < -13, Cloudy < -11, switch at -10. With the switch left at -4, clouds would have to warm the sky by 12°C instead of 5.4°C before the roof closes. Any future "apply K-factors" automation has to handle the limits in the same step.

**Consequence for the build order**: the cheapest useful feature is *"calibrate the humidity factor from a log"* -- one fitted parameter, then the existing optimizer runs as it is. It works with 50 h of data, where a free 7-parameter fit would be badly under-determined. The envelope fit (steps 4-5) only pays off with weeks of data.

### What v1.4 implements (browser version)

Steps 2 and 3 of the pipeline for the Solo history format, then a one-parameter fit instead of steps 4-5:

- Input: pasted text or files (several at once); `cgiHistData` lines and optionally the `cgiDebugData` page in the same box. Duplicated timestamps are used once, so overlapping downloads can be stacked to get past the 50 h limit. Also accepted: a JSON weather series `{ "fields": ["t", "tempC", "skyTempC", "lightMpsas", ...], "points": [[epochSeconds, ...], ...] }` as a logger that polls the Solo keeps it (columns found by name; `skyTempC` = corrected sky temperature; points may be 5/30/60-minute averages). A column `skyTempRawC` (= `rawir`) is used directly where it is filled: such rows need no K-factors, rows without it are recovered as before (both kinds can be mixed in one series; the status line says how many came from where). `parseSeriesDocument` reads it, `parseSoloHistory` merges both kinds.
- Filters: night = light > 17 mpsas (`LOG_NIGHT_MPSAS`; all samples if the light column is empty); glitch = one sample more than 4°C away from both neighbours while those agree (2-minute lines only, not applied to averaged series points). Clear samples are found in three steps, because clouds only ever read warmer: (a) rough cut, raw sky at least 15°C below ambient (`LOG_CLEAR_MIN_DEPRESSION`); (b) clear-sky edge: per 1°C bin of Ta the 10% quantile of the raw reading (`LOG_ENVELOPE_QUANTILE`), each bin votes for the humidity factor that reproduces its edge, the median vote wins (so bins that were cloudy throughout are outvoted); (c) keep everything up to 3°C above that edge curve (`LOG_CLEAR_BAND`). At least 30 clear samples are required.
- Fit: median raw reading per 1°C bin of Ta (bins with fewer than 3 samples dropped), scan of the humidity factor 0.50-1.60 in steps of 0.01 for the least squares against `getIrTemperature(Ta, 'clear', hf)`, result snapped to the slider (0.70-1.30, step 0.05).
- Result on the real 50 h log: 1.14 (fit error 0.53°C) -> slider 1.15 -> OPTIMIZE gives the same K-set as the hand analysis above. A log that is clear throughout passes steps (a)-(c) unchanged (755 of 755 night samples).
- Robustness, tested by warming 20/40/60/80% of the night samples of the real clear log by +6°C (thin cloud) or +12°C (cloud), in one block: the factor stays at 1.13-1.16 (slider 1.15) in 15 of 16 cases. The one failure (80% thin cloud from the start of the log: 1.32) has a fit error of 1.99°C and triggers the "Poor fit" warning (`LOG_POOR_FIT_RMS` = 1.2°C, the shift of one slider step). Wrong K-factors (defaults instead of the active set) give 1.79°C and the warning too. Before the edge step existed, thin cloud passed the rough cut and pulled the factor up by up to 0.19.
- Checked in a real browser (Chrome) with both real logs, a real debug page and a 30-day series; no console errors. Without light values the edge step picks the daytime (drier) branch of a day+night mix; the status line says "day and night mixed" in that case.
- v1.4.1: after OPTIMIZE the spread (std) of the logged clear nights is compared for the K-set on the sliders and the optimized one (`flatnessVerdict`, margin `LOG_FLATNESS_MARGIN` = 0.1°C, the Solo's resolution). Optimized worse by more than the margin: warning "keep the current K-factors". Within the margin: note "not flatter, mainly shifts the level by x°C". Optimized better: no extra line. No verdict when the sliders already hold the optimized values.
- v1.4.2: last status line after OPTIMIZE is about the limits (`limitAdvice`), for the K-set the user should end up with (the current one if the flatness warning says so, else the optimized one). Suggested Clear limit = first whole degree at least `LOG_LIMIT_MARGIN` (1°C) above the warmest logged clear reading, Cloudy = Clear + 2; never stricter than -13 / -11. Checked on the real logs: desert site with the optimized set -> Clear < -10, Cloudy < -8; northern site with its hand-tuned set -> standard limits fit (its own Clear limit is -15); southern site with its old set -> Clear < -8, Cloudy < -6 (the owner had found -7 / -5 by hand).
- Not in v1.4: Windows log files, Python version, free K fit, direct fetch from the device.

### 30-day check (same site, hourly series from a logger, 2026-11-09 to 2026-12-09)

The site's own logger polls the Solo and keeps hourly averages for a month. Assumption: the K-factors on the device did not change in that month (to be confirmed by the owner).

- 315 night hours, about half of them cloudy. The tool keeps 144 clear hours from 18 nights, Ta 7.1-17.7°C, and finds the humidity factor **1.14** (fit error 0.66°C): the same value as from the 50 h log alone, now over a 10°C range instead of 7°C.
- The K-set from the 50 h log (K1=46 K2=46 K3=0 K4=129 K5=150 K6=25 K7=20) applied to these 144 hours: mean -17.9°C, std 1.44°C, warmest -14.5°C. No clear hour above the -13°C limit. With the K-factors active on the device: mean -12.0°C, 110 of 144 above -13°C (one more sits exactly at -13.0).
- Humidity on the clear hours: 73-90% RH. Remaining trend with the new K-set: +0.13°C per % RH (-18.6°C at 70-80%, -17.5°C at 85-90%); removing it lowers the spread only from 1.44 to 1.36°C (dew point: 1.27°C). So within this humidity range a fixed K-set is enough; a humidity-dependent correction would gain about 0.1-0.2°C. Still untested: clear nights below 70% or above 90% RH, and nights warmer than 18°C (all night hours above 18°C in that month were cloudy).
- **Flatness, honest count**: on the 50 h log the candidate was clearly flatter than the active set (std 0.62 vs 0.85°C, trend with Ta -0.02 vs -0.31°C per °C). On 7 days it still is, slightly (1.10 vs 1.19). **On the 30 days it is not** (1.44 vs 1.39; trend +0.22 vs -0.12): the raw IR rises by 0.66°C per °C in the 50 h, but by 0.86 over the month. So over the month the candidate mainly moves the level (-12.0 -> -17.9°C), i.e. it allows standard limits instead of hand-moved ones. Whether it is flatter over the year rests on the model alone. Recommendation given to the owner: no measured reason to change that Solo now. The owner switched to the candidate set on 2026-12-09 anyway (between 17:10 and 17:40 UTC; from then on raw minus shown value equals Td of the new set within 0.04°C). Series rows before that moment were made with the old set and carry no raw value: recover them with 43 / 113 / 0 / 50 / 109 / 25 / 19, never with the K-factors that are active now.
- **Real clouds, first check** (the 171 night hours of that month that were not clear): candidate K-set with limits moved by 6°C (Clear < -13, Cloudy < -11, switch > -10) against the device as it runs today (Clear < -7, Cloudy < -5, switch > -4), hour by hour. The switch closes in all 100 hours in which it closes today, plus 13 borderline hours (today -4.2 to -5.5°C). No hour that is cloudy or overcast today becomes clear; 16 of 189 "clear" hours become "cloudy". The candidate is slightly stricter because the K-set shifts warm nights less (-4.0°C at 20°C) than cold ones (-6.6°C at 7°C). Hourly means, so not identical to the device's per-sample verdict.
- A plain `Ta - Ts >= 15` filter is not enough on such a log: it let 223 hours through and gave 1.26 with a fit error of 3.1°C. Hence the edge step.
- For a logger: store the **raw IR value** (`rawir` of `cgiLastData`) next to the corrected sky temperature, as column `skyTempRawC`. Then the series does not depend on the K-factors that were active, and stays continuous when they are changed. Checked with the 30-day series plus a synthetic raw column: same factor (1.14) with right, wrong or no K-factors.

### Second site: where the synthetic model does not fit (northern Europe, hourly series, 2026-11-09 to 2026-12-09)

Active K-factors 100 / -5 / 30 / 59 / 117 / 25 / -30 (hand-tuned; with K1 = 100 the correction is close to "ambient + 2.5", so the reading is roughly minus the sky depression). Limits Clear < -15, Cloudy < -11, switch > -10. Assumption: K-factors unchanged in that month.

- 314 night hours, 70 of them clear by the tool (14 nights, the last one on 27 November; the device's own verdict says 74). Ta -2.2 to 8.5°C, 66-84% RH.
- **The clear sky is only 15-18°C colder than the air there** (southern site: 23-26°C). Not known whether that is the sky (low, humid site), the sensor, or thin cloud on every "clear" night; the owner has to confirm some of the nights.
- Raw IR rises by about 1.05°C per °C of ambient (-17.6 at -1°C, -13.9 at 2.5°C, -9.1 at 7°C). The synthetic model cannot do more than about 0.8 at any humidity factor, so the calibration ends at 1.37 (outside the slider, used as 1.30) with a fit error of 1.21°C, just above the "Poor fit" limit.
- **The hand-tuned set beats the tool here**: on the 70 clear hours it reads -17.6°C with std 0.75 (all below -15); the optimizer's set for -10..30°C at 1.30 (54 / -3 / 0 / 200 / 148 / 25 / 1) reads -16.3°C with std 1.04. Recommendation given: leave that Solo as it is.
- Open risk, not shown by data: a correction that grows 1:1 with temperature also shifts clouds. By the synthetic model, "cloudy" would read -13 to -15°C at 20-30°C, below the switch at -10. The model already fails on this site's winter slope, so this needs clear and cloudy nights above 10°C before anything is concluded.
- Consequences for the tool: (1) warn when the optimized set is less flat on the user's own log than the current one (done in v1.4.1); (2) this is the case for the free fit against the measured clear-sky edge (pipeline steps 4-5), which needs months of data, ideally with the raw IR column.

### Third site: desert coast, the report that started this (50 h Solo log from the user, 2026-12-07 to 2026-12-09)

Active K-factors 75 / 150 / 0 / 58 / 182 / 30 / 0 (from this optimizer at a dry setting, K6 raised by hand). The Solo has an anemometer.

- 714 clear night samples from 2 nights, Ta 18.9-29.2°C, 30-60% RH, dew point 8.5-12.2°C. Clear sky 18-24°C colder than the air.
- **Both complaints are over-correction, not a humidity change**: the raw IR rises by 0.41°C per °C of ambient, the active correction by 0.91. So the shown sky temperature climbs from -9°C in the evening to -3.5°C before sunrise and sits at -11 to -12.6°C by day. The dew point stayed at about 10°C through both nights; relative humidity rose only because the air cooled.
- Tool: humidity factor 1.50 (outside the slider, 1.30 used), fit error 0.70°C. Optimizer for 8-40°C at 1.30: K = 35 / -77 / 0 / 50 / 80 / 25 / 30. On the log: std 0.48°C (active 1.43), trend +0.02°C per °C (active -0.50), dry day -12.8°C against nights -13.0°C (active: -11.4 against -6.5).
- **The level cannot be set with K-factors here**: clear nights read -13.0°C (max -11.4, 309 of 714 above -13), not the -18°C target, because the real sky is 3-5°C warmer than the model at 1.30. Optimizing at 1.50 changes little (34 / -100 / 0 / 50 / 131 / 25 / 30, mean -13.6): the bounds K1 >= 30, K2 >= -100, K6 <= 25, K7 <= 30 are reached. The limits have to move instead. The new set shifts the reading by -15.9 / -8.2 / -3.1 / +1.3°C at 10 / 20 / 30 / 40°C, so "move the limits by the same amount" does not work either.
- **Humidity that does not follow temperature, measured**: two days at the same ambient (34.6°C), dew point 10.1 vs 15.3°C: raw IR 6.7 vs 10.7°C, i.e. about 0.8°C per °C of dew point. With the new K-set that humid day reads -9.6°C (-11.3 to -7.3). An episode with dew point up to 19°C and wind (last 4 h of the log) reads -6.2°C (-7.9 to -1.6); cloud or humid air: not known. So humid clear sky and cloud can overlap at this site whatever the K-factors.
- Within the two clear nights a humidity input gains nothing (raw IR from Ta alone: rms 0.48°C; plus RH 0.43; plus dew point 0.45): the dew point hardly moved. The between-days comparison says dew point, not relative humidity, is the candidate input for pipeline step 6.
- Consequences for the tool: (1) fitted factors so far are 1.14, 1.37 and 1.50, never below 1.0: the model's clear sky is too cold for all three real sites, and the slider ends at 1.30; (2) the status line "309 of 714 above -13" states the problem but not the remedy: hence the limit advice of v1.4.2.

### Data needed from a user

2-4 weeks of log including several clear nights across the site's night-time temperature range, sample interval of 5 minutes or shorter, the K-factors active during logging, the ambient source (RH or IR sensor) and the device type (Windows software or Solo).

### Open points

- Solo `cgiHistData` / `cgiLastData` layout: settled (see above). Still unknown: layout of the Solo `userdata.csv` and of a typical Windows user data file.
- The Solo history has no raw IR value, so step 2 (inversion with the active K-factors) is mandatory for it.
- The first real sample (northern Europe, December, 50 h) was overcast throughout (`clouds` -6.7 to -1.3, never clear): fine as a format reference, useless for fitting. A fit needs a site and period with clear nights.
- How a user collects more than 50 h: merge repeated `cgiHistData` downloads in the browser, or let a logger poll the Solo and load its JSON series (supported, see above).
- Build order: (1) **done in v1.4** -- import of a Solo `cgiHistData` dump + active K-factors, night filter, humidity-factor calibration, measured points drawn over the synthetic curve; (2) **done in v1.4** -- old vs. new K-factors scored on the log; (3) **done in v1.4.2** -- limit recommendation from the logged clear nights (see "Limits must move with the K-factors"); (4) envelope + free fit for long logs; (5) humidity diagnosis. Python version (`--log file`, and it could fetch from the Solo directly since CORS does not apply outside a browser) afterwards.
- Getting K-factors into the Solo automatically: needs the save request of the password-protected config page (unknown). Options: a local helper script that reads `cgiDebugData` + `cgiHistData`, calibrates, and writes K-factors *and* limits after confirmation; or Lunatico building the calibration into the Solo's own web pages (same origin, so direct read and write).

---

## Future Development Ideas

### High Priority
- [ ] Import/export K-factor configurations (JSON)
- [ ] Historical data analysis from CloudWatcher logs -- Solo history: humidity-factor calibration done in v1.4 (browser); Windows .csv and free fit open, see "Log-Based Fitting" above
- [ ] Comparison mode: overlay multiple configurations
- [ ] Print-friendly report generation

### Medium Priority
- [ ] Wind filtering simulation module
- [ ] Multi-sensor support (multiple CloudWatchers)
- [ ] ASCOM/INDI integration for live readings
- [ ] Mobile-responsive web version

### Low Priority / Research
- [ ] Machine learning approach (train on real clear-sky data)
- [ ] Automatic climate detection from coordinates
- [ ] Integration with weather APIs for humidity estimation
- [ ] Long-term drift monitoring and alerts

---

## Testing Guidelines

### Unit Tests to Implement

```python
def test_T67_near_pivot():
    """T67 should use linear formula when |K2/10 - Ta| < 1"""
    
def test_T67_far_from_pivot():
    """T67 should use logarithmic formula when |K2/10 - Ta| >= 1"""

def test_Td_default_values():
    """Default K-factors should produce Td ≈ 0.33 × Ta"""

def test_optimization_reduces_variance():
    """Optimized K-factors should have lower Tsky variance than defaults"""

def test_clear_sky_below_threshold():
    """Optimized clear sky Tsky should always be < -13°C"""

def test_cloudy_above_threshold():
    """Cloudy sky Tsky should be > -11°C for proper detection"""
```

### Manual Validation

1. Set optimized K-factors in CloudWatcher
2. Wait for clear night with 10°C+ temperature swing
3. Sky Temperature graph should be horizontal
4. If rising with temp → increase K1
5. If falling with temp → decrease K1

---

## Reference Links

- [Lunatico CloudWatcher Manual](https://lunaticoastro.com/aagcw/enhelp/)
- [Appendix 6: Sky Temperature Correction Model](https://lunaticoastro.com/aagcw/enhelp/)
- [Appendix 7: Tuning The Sky Temperature Model](https://lunaticoastro.com/aagcw/enhelp/)
- [SciPy Differential Evolution](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.differential_evolution.html)

---

## Glossary

| Term | Definition |
|------|------------|
| **Ta** | Ambient temperature (°C) |
| **Ts** | IR sensor raw reading (°C) |
| **Td** | Correction value (°C) |
| **Tsky** | Corrected sky temperature = Ts - Td |
| **T67** | Cold weather adjustment factor |
| **Thermopile** | IR sensor element measuring thermal radiation |
| **Differential Evolution** | Global optimization algorithm |
| **Humidity Factor** | Multiplier for atmospheric moisture (0.7-1.3) |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01 | Initial Python version with matplotlib GUI |
| 1.1 | 2024-01 | Added Lunatico reference line, improved layout |
| 1.2 | 2024-01 | JavaScript/HTML version for browser use |
| 1.3 | 2026-12 | Max Temp slider extended from 45 to 55°C, Arabian Gulf preset (both versions), README FAQ on humid nights, log-based fitting concept |
| 1.4 | 2026-12 | Browser version: humidity factor calibrated from a Solo log (`cgiHistData` + optional `cgiDebugData`) or from a logger's JSON series; clear samples found by the clear-sky edge, so logs with cloudy nights work; a logged raw IR column needs no K-factors; logged clear nights shown in plot 1 and scored for current vs. optimized K-factors. Online copy on GitHub Pages, first tagged release. Python version unchanged (still 1.3) |
| 1.4.1 | 2026-12 | Browser version: after OPTIMIZE the status text says so when the optimized K-factors are not flatter on the user's own log than the current ones (warning or note). Second real site documented, where the hand-tuned K-set beats the model-based one |
| 1.4.2 | 2026-12 | Browser version: last status line after OPTIMIZE says whether the standard limits fit the logged clear nights, and suggests Clear/Cloudy limits if not. Third real site documented (desert coast): over-correction found, level not reachable with K-factors, dew point shifts the reading |

---

## Releases and Hosting

- **Online copy**: GitHub Pages serves the `main` branch (root folder) at `https://joergs-git.github.io/cloudwatcher-optimizer/`. Every push to `main` is live there a minute later; `index.html` only forwards to `cloudwatcher_optimizer.html`. The page is https, a Solo on the LAN is http: one more reason why the tool cannot fetch from the device (mixed content) and works with copy/paste.
- **Release**: bump the version in the header of `cloudwatcher_optimizer.html` and in the version history below, merge to `main`, tag `vX.Y.Z`, create a GitHub release with `cloudwatcher_optimizer.html` attached (first one: v1.4.0).
- **Lunatico's copy** (`lunaticoastro.com/aagcw/cloudwatcher_optimizer.html`) is a file they uploaded; send them the new file after a release.
- Never in tracked files: site names, coordinates, IP addresses, device serial numbers, names of private repos or domains. Real logs stay in `tasks/data/`.

---

## Contact / Attribution

- **Physics Basis**: Lunatico Astronomia documentation
- **License**: MIT

---

*Last updated: December 2026*
