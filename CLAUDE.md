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
├── cloudwatcher_optimizer_interactive.py  # Python GUI tool
├── index.html                             # JavaScript/HTML version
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
    'namibia':          ClimateProfile("Namibia (Desert)", 5, 40, 22, 0.65),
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

UI Elements:
├── Climate sliders (min/max temp, humidity)
├── K-factor sliders (K1-K7)
├── Optimize button
├── Results display box
└── 4 canvas plots
```

---

## Log-Based Fitting (Concept -- not implemented yet)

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
- **Ta used by the correction** = temperature of the RH sensor if installed, otherwise the IR sensor's own temperature (Solo: selectable "Source of ambient temperature").
- **All K = 0** makes the device report the raw IR reading (manual, Appendix 6).
- **Lunatico's own tuning** (Appendix 7) is done by eye on a clear day: downward trend with rising Ta -> more correction (K1 33->38 below 25°C; K3 4-10 with K4=K5=100 above 30°C); horizontal but offset -> K2. No guidance for K6/K7.
- The INDI driver (`indi-aagcloudwatcher-ng`) applies K1-K5 only (no T67).
- Lunatico hosts a copy of this tool at `lunaticoastro.com/aagcw/cloudwatcher_optimizer.html` -- repo changes do not reach it automatically.

### Pipeline

1. **Import** (browser, `FileReader`, the file never leaves the machine): auto-detect delimiter (`,` `;` tab), decimal comma and °C/°F; map columns by header with a manual mapping fallback (the order is user-defined, see above). Required: timestamp, sky temperature, ambient temperature. Optional: humidity, dew point, light/darkness, rain, wind, cloud flag.
2. **Recover the raw IR reading**: if only the corrected sky temperature is logged, invert it exactly with the K-factors that were active while logging: `Ts = Tsky_logged + calculateTd(Ta, K_logged)`. The user enters those K-factors (the K sliders already exist). The K-factors must be constant over the log, or the log is split per K-set. No need to run the device with K=0, so cloud protection stays active.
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

Clear throughout (high pressure, 1031-1035 hPa; assumed from steady readings, not confirmed by camera). Ambient 5.4-25.2°C, humidity 34-87%. Active K-factors came from this optimizer at a dry setting (K1=43 K2=113 K3=0 K6=25 K7=19).

- The correction made things *worse* than no correction: raw IR varied by std 1.85°C over the 50 h, the corrected sky temperature by 3.32°C.
- Clear nights read -11.6°C on average (687 of 755 night samples above -13°C), clear days -17.3°C. Same pattern as the Abu Dhabi report: warm at night, cold by day.
- Sky depression `Ta - Ts`: 22.9°C at night (82% RH) vs 30.4°C by day (54% RH). Dew point was *higher* by day, so it is relative, not absolute, humidity that tracks the effect.
- **Humidity factor that makes the synthetic clear curve match the log: 1.15 at night (rms 0.69°C, as good as a free straight line with 0.64°C), 0.92 by day (rms 2.46°C, poor)**. The Mediterranean preset's 0.9 is 5.9°C off at night.
- Re-running the *unchanged* optimizer with 0-35°C and humidity factor 1.15 gives K1=46 K2=46 K3=0 K6=25 K7=20. Applied to the logged raw values: nights -17.8°C mean, std 0.62°C, max -16.0°C (no sample above -15°C); days -21.6°C. Synthetic cloudy curve still reads -3.7 to +5.4°C.
- Not validated: real clouds (none in the log), summer nights (night range was only 6.5-13.7°C).

**Consequence for the build order**: the cheapest useful feature is *"calibrate the humidity factor from a log"* -- one fitted parameter, then the existing optimizer runs as it is. It works with 50 h of data, where a free 7-parameter fit would be badly under-determined. The envelope fit (steps 4-5) only pays off with weeks of data.

### Data needed from a user

2-4 weeks of log including several clear nights across the site's night-time temperature range, sample interval of 5 minutes or shorter, the K-factors active during logging, the ambient source (RH or IR sensor) and the device type (Windows software or Solo).

### Open points

- Solo `cgiHistData` / `cgiLastData` layout: settled (see above). Still unknown: layout of the Solo `userdata.csv` and of a typical Windows user data file.
- The Solo history has no raw IR value, so step 2 (inversion with the active K-factors) is mandatory for it.
- The first real sample (northern Europe, December, 50 h) was overcast throughout (`clouds` -6.7 to -1.3, never clear): fine as a format reference, useless for fitting. A fit needs a site and period with clear nights.
- How a user collects more than 50 h: merge repeated `cgiHistData` downloads in the browser, or a small poller script.
- Suggested build order: (1) import of a Solo `cgiHistData` dump + active K-factors, night filter, humidity-factor calibration, measured points drawn over the synthetic curve; (2) old vs. new K-factors scored on the log; (3) envelope + free fit for long logs; (4) humidity diagnosis + limit recommendation. Browser version first, Python CLI (`--log file.csv`) afterwards.

---

## Future Development Ideas

### High Priority
- [ ] Import/export K-factor configurations (JSON)
- [ ] Historical data analysis from CloudWatcher logs (.csv) -- concept: see "Log-Based Fitting" above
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

---

## Contact / Attribution

- **Original Tool**: Created with Claude AI assistance
- **Physics Basis**: Lunatico Astronomia documentation
- **License**: MIT

---

*Last updated: December 2026*
