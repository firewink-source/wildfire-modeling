# Alignment: methodology and calculations

The **Alignment** layer marks where the wind blows **straight up a steep slope**. Those are the places where wind and slope add together and a fire can make its fastest uphill runs. In a **downslope windstorm** (a Santa Ana PDS event) it instead marks the lee slopes and canyons that run **with** the wind (section 1b). This document explains how the course calculates the layer and how it picks the wind it uses.

## 1. The calculation, cell by cell

Each map cell has a **slope** (degrees) and an **aspect** (the compass direction the slope faces), both from USGS 3DEP elevation.

| Step | Quantity | How |
|---|---|---|
| 1 | Upslope direction *u* | aspect + 180° |
| 2 | Direction the wind blows **toward**, *t* | wind direction (from) + 180° |
| 3 | Direction match | cos(*u* − *t*), set to 0 if negative |
| 4 | Steepness factor | slope ÷ 25°, capped at 1 |
| 5 | **Alignment A** | direction match × steepness factor |

**A = max(0, cos(u − t)) × min(1, slope / 25°)**

- A = 1: the wind blows straight up a slope of 25° or steeper.
- A = 0: the wind blows across or down the slope, or the ground is flat.

### Classes shown on the map

| Class | A | Colour |
|---|---|---|
| Strong | above 0.70 | red |
| Moderate | 0.50 to 0.70 | orange |
| Weak | 0.35 to 0.50 | yellow |
| Not shown | below 0.35 | none |

### Worked example

A slope of 20° facing 040° (north-east). Wind **from** 030°.

- Upslope direction *u* = 040° + 180° = 220°
- Wind toward *t* = 030° + 180° = 210°
- Direction match = cos(220° − 210°) = cos 10° = 0.985
- Steepness factor = 20 ÷ 25 = 0.80
- **A = 0.985 × 0.80 = 0.79 → strong**

### A band of wind directions

In a strong wind event the direction swings. The layer can be calculated for a **band** of directions, every 5°, and each cell keeps its **highest** value:

**A_band = max over directions d in the band of A(d)**

Example: Palisades uses 20° to 70° (north-northeast to east-northeast), so a cell is marked if it lines up with **any** direction in the swing.

## 1b. Downslope windstorms (Santa Ana PDS)

In a Santa Ana the wind comes **down** the mountains. It pours down the lee slopes and is funnelled down canyons that run the same way it does. Fires run downhill with it, toward the homes at the canyon mouths. For scenarios marked as a PDS Santa Ana (Palisades, Eaton), the layer uses:

| Step | Quantity | How |
|---|---|---|
| 1 | Downslope direction | aspect |
| 2 | Direction match *m* | cos(aspect − *t*)², 0 if the cosine is negative |
| 3 | Steepness factor *s* | slope ÷ 20°, capped at 1 |
| 4 | Canyon factor *k* | canyon bottoms (terrain position below −10 m): 0.65 to 1 |
| 5 | **Alignment A** | *m* × max(*s*, *k*) |

Water is excluded. Squaring the direction match narrows it to about ±33° for "strong".

**Palisades:** wind from 20° to 70° marks the canyons draining south and southwest off Temescal Ridge into Palisades Highlands and toward Marquez Knolls.

## 2. Which wind the layer uses

The layer is only as good as its wind. A gusty station in the wrong place can paint the wrong slopes red, so the course chooses the wind in this order.

1. **A direction set by a lesson step.** Some steps show alignment for one stated wind (for example, "a south wind"). The legend says so.
2. **A representative weather station.** When you tap a station, the course checks whether it represents the fire. It is used only if **all** of these are true:
   - it is within **5 miles** of the fire;
   - it is within **1,000 ft of elevation** of the fire;
   - it sits in the **same terrain position** as the fire (ridge or upper slope, mid-slope, or valley or canyon bottom);
   - it is not flagged for an inversion, a marine layer or a sheltered site.

   A representative station's wind is used. In a strong or PDS event it is used as a ±10° band.
3. **The dominant flow, in strong or PDS events.** If the event is a **Particularly Dangerous Situation**, or sustained winds reach **30 mph or more**, a single station's reading is not trusted over the regional flow. The layer uses the scenario's dominant wind band (for Palisades, 20° to 70°; for Eaton, 330° to 30°). If the scenario has no band, it uses the wind in the weather inputs ±15°.
4. **Otherwise, the wind in your weather inputs.** If a station you tapped is not representative, the legend says why, so you can weigh it against other evidence.

### Terrain position

Terrain position comes from the **topographic position index (TPI)**: a cell's elevation minus the average elevation around it (within 10 grid cells).

| TPI | Position |
|---|---|
| more than +30 m (about +100 ft) | ridge or upper slope |
| −30 m to +30 m | mid-slope |
| less than −30 m (about −100 ft) | valley or canyon bottom |

A ridge station and a fire in a canyon bottom feel different winds, even when they are close together.

## 3. When it recalculates

- When you turn the layer on.
- When you **tap a weather station**: the course checks the station, recalculates, and shows the reason in the legend.
- After each model **Run**.

## 4. Palisades example (7 January 2025)

- The event was a **PDS** Santa Ana, so the dominant flow sets the layer: winds from **20° to 70°**, pushing the fire **west to southwest**.
- **Malibu Hills RAWS** and **Topanga RAWS** are each **more than 5 miles** from the origin, so neither replaces the dominant flow, even though both were reporting north-east winds.
- It is a downslope windstorm, so red marks the **canyons and lee slopes that run with the wind**: the canyons draining south and southwest into Palisades Highlands and toward Marquez Knolls.

## 5. Limits

- Alignment is **terrain and wind direction only**. It does not include fuel. Channelling is approximated from canyon position; mountain waves are not modelled directly.
- Wind speed changes how much alignment matters, not where it is.
- It is calculated in the course from USGS terrain. It is not an outside data product.
