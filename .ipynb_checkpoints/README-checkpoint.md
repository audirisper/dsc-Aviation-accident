# Aviation Accident Analysis

Which aircraft makes and models have the least severe outcomes when an accident happens? This analysis answers that for an aviation insurer, using NTSB accident data.

## Business problem

The client is an airline and airplane insurer. It wants to know which aircraft makes and models have:

- a **low rate of total destruction** in an accident, and
- a **low likelihood of fatal or serious injury** to the people on board,

and which general conditions affect these outcomes.

The client set four constraints:

- **Professional builds only:** amateur-built aircraft are excluded.
- **Aircraft that could still be active:** a 40-year maximum lifetime, so accidents from 1983 onwards.
- **Separate recommendations** for small aircraft and for larger passenger aircraft.
- **Statistically robust claims:** every ranked make or make/model must have at least **30 accidents**.

## Data

The source is `data/AviationData.csv`, the NTSB aviation accident database. It has 88,889 records from 1948–2022 and 31 columns. Each row is one aircraft involved in an accident or incident.

`Aviation_Accidents_Cleaning.ipynb` produces the cleaned file, `data/AviationData_cleaned.csv`, with **60,367 rows**:

| Step | Rows removed | Rows left |
|---|---|---|
| Raw data | | 88,889 |
| Events before 1983 | 3,600 | 85,289 |
| Amateur-built or build unknown | 8,329 | 76,960 |
| Not an airplane, or category unknown after imputation | 10,634 | 66,326 |
| Missing make or model | 24 | 66,302 |
| No injury information at all | 152 | 66,150 |
| 0 people recorded on board | 966 | 65,184 |
| Multi-aircraft events (injury counts are event totals copied onto each aircraft) | 1,483 | 63,701 |
| Makes with fewer than 50 accidents | 3,334 | 60,367 |

## Method

1. **Cleaning** (`Aviation_Accidents_Cleaning.ipynb`)
   - Filter to 1983 onwards, professional builds and airplanes. Missing aircraft categories are filled with the most common recorded category for each make.
   - Standardise make names (case, punctuation, company suffixes, known aliases). Keep makes with at least 50 accidents.
   - Build a unique `Make.Model` identifier, because model labels such as `35` are shared across makes.
   - Tidy weather, engine type, number of engines, purpose of flight and phase of flight.
   - Drop columns that are more than 50% empty.
2. **Measures**
   - `fatal_serious_fraction` = (fatal + serious injuries) / people on board. People on board is the sum of all four injury columns, so it includes crew.
   - `destroyed` = 1 if the aircraft was destroyed, 0 if it had substantial or minor damage, and empty if the damage is unknown.
3. **Small vs large:** the data has no seat-capacity column. A make/model counts as **large** if the 90th percentile of people on board across its accidents is above **20**. This captures capacity even when an airliner flies with crew only, such as a cargo 747.
4. **Analysis** (`Aviation_Accidents_Data_Analysis.ipynb`)
   - Use `groupby` (split-apply-combine) by make, make/model and factor, keeping groups with at least 30 accidents.
   - Charts show ±2 standard-error bars (about 95% confidence) where differences matter.

## Key visuals

**Injury risk by make, small vs large**

![Injury risk by make](images/makes_injury_risk.png)

**Large aircraft types**

![Large aircraft types](images/large_types_injury_risk.png)

**Small aircraft types: ten lowest-risk**

![Small aircraft types](images/small_types_injury_risk.png)

**Weather condition**

![Weather](images/factor_weather.png)

More charts are in [images/](images/): destroyed rate by make, phase of flight and number of engines.

## Recommendations

All figures describe the outcome *given that an accident happened*. Each pair of numbers is the injury fraction, then the destroyed rate.

### Small aircraft (20 or fewer people on board)

| Recommendation | Accidents | Injury fraction | Destroyed rate |
|---|---|---|---|
| **Cessna 180/185 family** | 1,853 | 0.124 | 0.090 |
| Maule (make) | 567 | 0.153 | 0.092 |
| Aviat (make) | 229 | 0.207 | 0.070 |
| Diamond (make) | 166 | 0.225 | 0.073 |
| Cessna 152 (common trainer) | 2,131 | 0.151 | 0.149 |
| Cessna 172 (common trainer) | 1,617 | 0.204 | 0.114 |
| *Typical small type (median across 351 types)* | | *0.289* | *0.213* |

The Piper PA-28-140 is a common type that does worse than typical: 885 accidents, 0.312 injury fraction, 0.232 destroyed rate.

### Large passenger aircraft (more than 20 people on board)

| Recommendation | Accidents | Injury fraction | Destroyed rate |
|---|---|---|---|
| **Boeing 777** | 45 | 0.022 | 0.045 |
| **Bombardier CL-600-2B19** | 36 | 0.022 | 0.036 |
| **Boeing 737-7H4** | 32 | 0.037 | 0.000 |
| McDonnell Douglas (make) | 341 | 0.042 | 0.092 |
| Bombardier (make) | 109 | 0.063 | 0.081 |
| Embraer (make) | 143 | 0.070 | 0.103 |
| Boeing (make, the most evidence) | 1,492 | 0.067 | 0.114 |

**Be cautious with:**

- **Boeing 737-200:** 0.247 injury fraction, 0.423 destroyed rate.
- **Beech 1900C:** 0.316 injury fraction, 0.290 destroyed rate.
- **Airbus A320:** 0.188 injury fraction, 0.429 destroyed rate. This result is uncertain: the sample is only 32 accidents and 53% of the records are from outside the US.

The DC-10-10 and 727-200 also score low, but their median accident years are 1987 and 1989.5. They are unlikely to still be in passenger service.

## Factors that affect safety

**1. Weather.** Accidents in poor visibility (IMC) are about three times as severe as in good visibility (VMC):

| Group | Weather | Accidents | Injury fraction | Destroyed rate |
|---|---|---|---|---|
| Small | VMC | 50,778 | 0.224 | 0.167 |
| Small | IMC | 4,587 | 0.684 | 0.601 |
| Large | VMC | 1,562 | 0.045 | 0.067 |
| Large | IMC | 340 | 0.151 | 0.262 |

**2. Phase of flight** (1983–2007 only). Taxi and landing accidents are mild: injury fractions of 0.022 and 0.034. Maneuvering (0.534), climb (0.386), approach (0.345) and cruise (0.338) accidents are severe.


## Limitations

- **Severity, not frequency.** There are no flight hours in the data, so these measures show how bad an accident is once it happens, not how often accidents happen.
- **Crew included.** Occupant counts include crew, and passengers can't be separated out.
- **Foreign reporting bias.** Foreign accidents enter the database mostly when they are serious. Non-US records of large aircraft average 0.148 injury fraction against 0.039 for US records.
- **Phase of flight gap.** Phase of flight is not recorded from 2008 onwards.
- **Multi-aircraft events excluded.** Mid-air collisions and other multi-aircraft events are excluded, because their injury counts are event totals rather than per aircraft.
- **Model variants split.** Sub-variants (e.g. `172` vs `172N`) are kept as separate types.
- **Estimated size.** Aircraft size is estimated from people on board, not from certified seat capacity.



