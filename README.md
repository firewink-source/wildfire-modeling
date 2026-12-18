# Wildfire Modeling: From First Report to Forecast

**A research course on wildfire behavior modeling and fire weather, taught the way an analyst works: from the first report of smoke to a spread forecast.**

© 2026 Chase Wink. All rights reserved.
**Research purposes only. Not for operational use.** See [LICENSE.md](LICENSE.md).

---

## What this is

An interactive, browser-based course that combines:

- **Lessons** on fire behavior modeling, fire weather and California's wind regimes;
- **Real-fire scenarios** rebuilt on real terrain, fuels, imagery and public incident information;
- **Practice scenarios** on fictional landscapes, with the same tools and data types as the real ones;
- **A fire growth simulator** (FARSITE-style elliptical spread with crown fire and spotting) that runs in the browser;
- **Knowledge checks and exams** with explanations.

It is written for people learning to analyze fire behavior: reading the first report, locating a new start, choosing weather inputs, running and calibrating a model, and briefing its limitations.

## Course contents

### Part 1: Fire modeling
1. How fire models think
2. Choosing the right model
3. Fuels, moisture and wind
4. Landscapes and terrain
5. Locating a new start from camera smoke
6. Running FARSITE-style growth
7. Crown fire and spotting
8. Calibration: making the model spread faster, within reason
9. Limitations and how to brief them
10. Alignment: what lines up, and why it matters

### Part 2: Wind
11. Foehn winds: how a high and a low make a downslope wind
12. California's foehn winds: which wind, where (interactive county map)
13. Santa Ana winds: how they shift, and where they line up
14. Sundowner winds: Santa Barbara's evening downslope wind
15. Diablo and North winds: the Bay Area, Wine Country and the Sacramento Valley
16. Mono winds: the central Sierra's east wind
17. The Konocti wind, part 1: Clear Lake's daily cycle
18. The Konocti wind, part 2: what it does to a fire
19. Case study: the Glenhaven Fire, 4 October 2024

### Part 3: Moisture and the night
20. Tropical storm remnants and fire (including Rachel's remnants and the Bike Fire, 11 October 2026)
21. Nights that do not recover: nocturnal drying

### Part 4: Thunderstorms and the Eastern Sierra
22. Thunderstorms and fire: the Owens Valley lightning, 24 July 2026 (storm radar and lightning time-lapse, outflow winds, the Rock Fire wind shift on 20 July, the lightning plan)
23. Modeling the rural Eastern Sierra: why Inyo County is hard (stations, radio, aircraft, first responders)

### Part 5: Fire sieges
24. The October 2017 fire siege: when there is nothing left to send (hour-by-hour siege map, the historic downslope windstorm, red flag wording before and after PDS, resource drawdown, two fuel maps, fire history)

### Real-fire scenarios
| Scenario | Date | Focus |
|---|---|---|
| Park Fire: the first three hours | 24 Jul 2024 | Camera triangulation, station choice, early growth |
| Highland Fire: a Santa Ana with no red flag | 30 Oct 2023 | Offshore wind without a warning |
| Glenhaven Fire: the Konocti wind | 4 Oct 2024 | Local wind, cameras across a lake, gust calibration |
| Boyles Fire: when the fuel map says "town" | 8 Sep 2024 | One-camera fix, no red flag, fixing a fuel map that calls a neighborhood non-burnable |
| Bike Fire: rain in the morning, a run in the afternoon | 11 Oct 2026 | The actual L A County radio; humidity in the 60s after showers; fine fuel moisture from the fuel stick, gusts as the model wind |
| Bain Fire: the river bottom, and the tankers that left | 19 May 2026 | The actual Perris ECC and fireground radio; arundo mapped as grass; air tankers diverted to a second fire and the no-divert |
| Eaton | Real fire | 7 Jan 2025, Altadena. Santa Ana gusts to 85 mph ground the aircraft; ember cast; station wind direction vs the fire. Real LA County Fire Dispatch and V-3 radio. |
| Palisades Fire: in alignment | 7 Jan 2025 | Wind, slope and canyon alignment |
| Cinder Complex: lightning in the Owens Valley (5-4 and 5-3 Fires) | 24 Jul 2026 | A lightning bust: five starts at once, aircraft grounded by the storm; model 5-4 in the flats, then 5-3 as a canyon wind turns it into Highway 395, each scored on its own origin; the actual Inyo County radio (Broadcastify feed 20029) |
| Tubbs Fire: the night there was nothing left to send | 8 Oct 2017 | The October 2017 siege: ridge vs valley stations, no suppression, arrival times when priority shifts to life safety, a city mapped as non-burnable; original CAL FIRE dispatch audio |

### Practice scenarios (fictional)
Pin it, forecast it, run it · Crown fire below Pine Flat · PDS red flag: Sulphur Canyon · Alignment in the North Fork · The night that would not lie down (nocturnal drying) · Diablo winds after dark · Sundowner at dusk

### Map exercises
Smoke north of Owl Ridge · Cameras looking at each other · Two smokes in a Santa Ana · Santa Ana chaparral run · Grass in the Sage Fire scar · Crown run toward Pine Flat · The wind shift came early

### Assessments
80 knowledge-check questions and three 16-question exams, each with explanations.

## Tools inside the course

- **Fire map and simulator:** pin an ignition, set weather and fuel moisture, run growth, read arrival-time bands, crown fire and spotting.
- **Weather panel:** wind speed and direction, gusts, temperature, humidity, dead and live fuel moisture, gridded winds.
- **Weather stations:** tap a station to load its reading; some include an hourly record.
- **Cameras:** real ALERTCalifornia frames (real fires) or rendered views (practice), with bearings and viewsheds for triangulation.
- **Forecast products:** NWS, SPC and Predictive Services products issued for each fire.
- **Incident feed and radio:** timed alerts from Watch Duty (real fires) and radio traffic. Lines marked **REC** are actual fireground radio recordings (Palisades Fire, 7 Jan 2025; Bike Fire, 11 Oct 2026; Bain Fire, 19 May 2026; Cinder Complex, 24 Jul 2026; Camp Fire first report, 8 Nov 2018; Tubbs Fire, 8 Oct 2017, from a CAL FIRE video posted by the California Fire Science Consortium), trimmed from public scanner recordings, with our own transcripts. The Tubbs Fire clips had background music from the video; it was removed with an audio separation model (Demucs), so some faint radio clicks and static are gone too. Where no recording exists, lines are voiced by a neural text-to-speech voice (Kokoro) mixed into radio sound cut from the Camp Fire recording (paging tones, key-up static, carrier noise, 110.9 Hz PL tone, squelch tail). Reconstructed lines in scenarios that have real recordings (Palisades) stay text only.
- **Layers:** satellite imagery, topographic and line layers, fuels, red flag areas, real mapped perimeters.
- **Interactive explainers:** pressure-pattern wind animation, foehn wind map, Santa Ana alignment, tropical remnant passage, Rachel at the Bike Fire, and "Read the night" station-trace exercise.

## Real and fictional content

- **Real-fire scenarios** use real terrain, fuels and imagery, and public incident information. Where something is estimated or reconstructed (for example, simulated radio voices or inferred winds), the course says so.
- **Practice scenarios** are fictional. Their stations, forecasts, alerts and radio traffic are invented for training and labelled "fictional".
- **Simulations are simplified models.** They are teaching tools, not operational predictions.

## Data sources and credits

| Source | Used for | Terms |
|---|---|---|
| National Weather Service, Storm Prediction Center, NOAA, Predictive Services | Forecasts, warnings, discussions, graphics, station observations | Public domain (U.S. government) |
| U.S. Geological Survey (The National Map, elevation) | Imagery, topographic maps, terrain | Public domain |
| LANDFIRE | Surface fuels, canopy base height and bulk density | Public domain |
| U.S. Census Bureau | Places, roads, population and housing | Public domain |
| ALERTCalifornia, UC San Diego | Camera imagery, with sponsor credits (PG&E, SDG&E, LADWP and others) | CC BY-NC-ND 4.0 |
| Watch Duty | Incident reports and alerts in real-fire scenarios, linked to each incident | Referenced with attribution |
| PulsePoint, IRWIN, NGFS | Public incident and detection information | Public sources, cited where used |
| NIFC (WFIGS, IRWIN incident records) | Fire perimeters and incident points of origin | Public domain (U.S. government) |
| NOAA GOES-18 Geostationary Lightning Mapper; NWS radar (Iowa Environmental Mesonet archive) | Lightning and storm time-lapse | Public domain (U.S. government) |
| adsb.lol | Archived ADS-B aircraft positions | Open data (ODbL) |
| NWS Bay Area and NWS Sacramento posts on X and Facebook; NOAA CPC and SPC outlook archives | Tubbs Fire briefing graphics, 2 to 8 Oct 2017 | U.S. government graphics, each linked to its post or archive page |
| Iowa Environmental Mesonet | Archived NWS text products, airport and RAWS observations (Tubbs Fire) | Public archive, cited where used |
| van Wagtendonk and Cayan 2008 (Fire Ecology 4:34); USFS ECOMAP sections; CAL FIRE perimeters 1985 to 2025 | Lightning map. Regions are the nine California fire bioregions; acres and shares are our own count, with each perimeter scaled to its recorded acres | Cited in the map |
| Van de Water and Safford 2011 (Fire Ecology 7:26); LANDFIRE 2016 Biophysical Settings; CAL FIRE perimeters 1985 to 2025 | Fire regime map. "Pace now" is our own estimate: area x 41 years / acres burned | Cited in the map |
| CAL FIRE FRAP | Historic fire perimeters (1964 Hanly Fire, October 2017 fires) | Public, cited where used |
| NWCG | Fire behavior and fire weather references | Cited where used |
| Published research and other references | Lesson background | Cited in each lesson's sources |

Contributions by Chase Wink: course design, scenario design, local knowledge, and supplied forecast graphics.

## Using the site

- Works in current desktop and mobile browsers (Chrome, Edge, Safari, Firefox). A desktop or tablet gives the best map experience.
- Progress is saved in your own browser on your device. Clearing site data resets it.
- Radio traffic is spoken by your browser where it supports speech; a transcript is always shown.

## Technical notes

- A static website: `index.html` plus image tiles in `tiles/`. No server code and no build step on the host.
- Hosted with GitHub Pages. `.nojekyll` tells Pages to serve the files as they are.
- To view a copy you are permitted to use, open `index.html` through any static web server (opening the file directly may block the map tiles).

## License

This course is **not open source**. All rights are reserved by Chase Wink. Viewing on the official website is permitted for personal, non-commercial research. Copying, reproducing, redistributing, adapting, teaching from or otherwise using the course, its code or its content requires the author's **prior express written consent**. Third-party materials remain under their own terms. The full terms are in [LICENSE.md](LICENSE.md).

## Disclaimer

This course is not an operational fire behavior analysis, forecast or warning service. Do not use it for incident, evacuation or public safety decisions. For real incidents, follow your agency's procedures and official sources, including the National Weather Service and the responsible fire and emergency management agencies.

## Contact

For permissions and questions, contact Chase Wink through the owner profile of this repository.

## Version

1.0, December 2026.
