# Multi-zone average usage profiles (MZA): methodology

Version 3, 4 December 2026 · Calculation reference MZA-17

[Deutsch](de/METHODIK.md) · [Repository overview and downloads](../README.md)

## Purpose and methodological basis

MZA assigns an average usage profile to a building type. The profile combines the assumptions for typical zones such as offices, corridors, canteens and dwellings. It can be used as input for single-zone and building-stock models where reliable zoning data are unavailable for individual buildings. It represents the typical mix of uses. Spatial differences between zones and coincident peak loads require more detailed inputs.

The original method derives the weighting from a worked example of heat transfer through external walls. If all walls have the same U-value and each zone's share of external wall area is proportional to its share of floor area, the sum of zone-level transmission losses can be expressed using an average period of use and an indoor temperature weighted by area and time. For other parameters in the DIN energy-balance calculation, the method selects weights according to each parameter's relationship to area and time. The derivation and weighting matrix are on pp. 993–995. [Karczewski, Bischof and Hörner (2024), paper 8-068-24](https://www.researchgate.net/publication/381440367_Evaluating_non-domestic_building_stock_simulation_based_on_single-zone_models_with_multi-zone_average_usage_profiles)

For 33 representative non-domestic building types, the study compared the multi-zone reference model **M**, single-zone models **S** using a predominant zone use, and single-zone models **S+** using MZA profiles. S+ reduced the spread in results relative to selecting a single use. On average, S+ underestimated the reference energy demand by 13% for heating, 12% for cooling and 1% for lighting. Some building types showed larger deviations. These results apply to the profiles, buildings and simulation assumptions of the original study. The V3 verification is described below. [Model comparison in the paper, pp. 995–999](https://www.researchgate.net/publication/381440367_Evaluating_non-domestic_building_stock_simulation_based_on_single-zone_models_with_multi-zone_average_usage_profiles)

## 1. Combine zoning data and usage assumptions

| Input | Role in the calculation |
|---|---|
| BBSR zoning study | Provides the floor-area shares of typical uses within non-domestic buildings, the sample building counts used to combine source categories, and flags identifying zones inside and outside the thermal envelope. The original repository description reports 5,690 energy performance certificates and 84 source categories for the mapping. |
| EnOB:dataNWG building typology | Defines the MZA target categories. The original analysis covers 11 main categories and 96 subcategories. V3 provides an additional operational profile for the catch-all category “Other non-domestic buildings”. |
| DIN/TS 18599-10:2025-10 | Provides 43 non-domestic profiles in Tables 6 and 7 and Annex A. Table 5 provides the residential assumptions for single-family houses (EFH) and multifamily buildings (MFH). Zones are mapped to standard profiles by use, allowing for changes in profile numbering. |
| Additional project assumptions | Complete the inputs for residential zones, resolve inherited schedules and define the reference approach to ventilation controls, parking and proxy profiles. |

Sources include the [BBSR study 37/2021](https://www.bbsr.bund.de/BBSR/DE/veroeffentlichungen/bbsr-online/2021/bbsr-online-37-2021.html), the [original repository description](../README.md#original-study-eceee-2024) and [DIN/TS 18599-10:2025-10](https://www.dinmedia.de/de/vornorm/din-ts-18599-10/389788970).

Usage assumptions are inputs to the energy balance. They include start times, hours of use per day, days of use per year, heating and ventilation schedules, temperature setpoints, illuminance in lux, minimum outdoor airflow and daily sensible heat gains from occupants and equipment. The general non-domestic values in the summary tables are checked against the detailed profiles. For example, Annex A.41 explicitly gives a heating setback of 0 K for nursing ward corridors. V3 uses that value. Detailed values for particular systems or visual tasks apply under the conditions specified for those cases.

## 2. Establish the building mix and reference floor area

**Total floor area** means the full reference area in the zoning data, including dwellings and parking. **Energy reference area (EBF, from the German *Energiebezugsfläche*)** means the thermally conditioned floor area used as the model's reference area. The **thermal envelope** is the spatial boundary V3 uses to estimate that area from the zoning data. For an individual building, use the conditioned floor area defined in its model. The V3 profiles use a statistical approximation.

1. Map the appropriate source categories to each target building category. When several categories are combined, their weights generally reflect their sample building counts. These weights describe the sample. The mapping accounts for overlaps evident in the category definitions. `HK_UK_3-3` uses a non-inpatient healthcare category as a proxy for partial inpatient care. For `HK_UK_12-0`, each of the 11 main categories contributes one eleventh of the zone mix.
2. Use the full-precision zone shares. Residential and parking areas are included on the total-floor-area basis. Any unallocated area is reported and carries no assumed usage profile.
3. For the EBF-based variant, exclude documented areas outside the thermal envelope, flagged as `P = 0` in the source. If that area accounts for a fraction *p* of the source category's total floor area, divide the remaining zone shares by *1 − p*. For example, with 100 m² of total floor area, 10 m² of documented area outside the envelope and 5 m² of unallocated area, the estimated EBF is 90 m². Of this, 85 m² are explicitly recorded as zones inside the envelope. The use and thermal conditioning of the remaining 5 m² are unknown. The `Flaechenbezug` sheet reports these quantities as shares of the total floor area.

An **envelope zone** is a zone identified in the source data as being inside the thermal envelope. Heating and ventilation provision are determined in the individual building model. V3 treats parking profiles 34 and 35 as unheated in the reference case. They contribute zero hours to the annual heating time and carry no weight in the averages for heating schedules, heating setpoints and heating setback. Applicable lighting and other usage parameters can still contribute to the total-floor-area profile.

## 3. Prepare zone parameters for the reference case

**Schedules.** The relevant schedules for non-domestic toilets (16), other ancillary spaces (18), circulation areas (19), storage, plant and archive rooms (20), and nursing ward corridors (41) are taken from the uses they serve, following the references in the standard. If there is a clear assignment, the ancillary zone inherits the applicable schedules as a set. If several parent zones qualify, split the ancillary space in proportion to the parent zones' floor areas. Each part inherits its parent's schedules and retains the ancillary space's other parameters. Nursing ward corridors use patient-room schedules where available and schedules from relevant clinical zones otherwise.

**Residential zones.** The reference case uses the total daily internal heat gains in Table 5, 45 Wh/(m²·day) for single-family houses and 90 Wh/(m²·day) for dwellings in multifamily buildings. It assumes two occupants in a 160 m² single-family house or an 80 m² apartment. Each occupant is present for 13.2 hours per day, including 8 hours asleep at 50 W and 5.2 hours awake and mostly seated at 65 W. This gives 738 Wh of sensible heat per person per day. Hotel guest rooms serve as a proxy for residential lighting use. An assumed 2.91 W/m² for approximately 843 hours per year gives around 2.45 kWh/(m²·year). After occupant and lighting gains are accounted for, the remainder is attributed to equipment. The split preserves the Table 5 total. Occupancy, floor area, lighting and the reference calendar are project assumptions. For example, the heating and heating-season ventilation schedules use 212 days. [Passipedia on occupant presence](https://passipedia.de/planung/energieeffizienz_ist_berechenbar/energiebilanzen_mit_dem_phpp/interne_waermequellen_in_abhaengigkeit_von_der_wohnflaeche#personen) · [IDAE on sensible heat from occupants](https://idae.es/en/news/thermal-wellbeing-climate-controlled-environment) · [DIN/TS 18599-4:2025-10](https://www.dinmedia.de/de/vornorm/din-ts-18599-4/389751575)

**Ventilation.** The general reference case uses `Vd_A` as the minimum outdoor airflow rate and sets `c_RLT = 0` and `F_RLT = 1` to calculate without a demand-control reduction. `Vd_A_Geb` is reported as an average over the available source values, with coverage information. For a specific ventilation strategy, use the system parameters applicable to that design. [DIN/TS 18599-7:2025-10, Equation 14 and Table 12](https://www.dinmedia.de/de/vornorm/din-ts-18599-7/390215105)

## 4. Aggregate zone parameters to building level

MZA uses three weighting schemes for quantitative parameters. Each starts with the zone's share of the selected reference floor area. The result is also multiplied by the corresponding source category's weight in the building mix.

| Weight | Calculation and purpose |
|---|---|
| `wa` | Zone floor-area share. Used for parameters weighted by area alone, such as the minimum outdoor airflow rate per unit area, `Vd_A`. |
| `wda` | Zone floor-area share × days of use per year. Used for quantities defined per day of use, such as daily heat gains or daily hours of use. |
| `wha` | Zone floor-area share × days of use per year × hours of use per day. Used for parameters such as illuminance, cooling setpoints and the descriptive average of annual days of use. |

For a weighted arithmetic mean, multiply each available value by its valid weight, sum the products, then divide by the sum of the same weights. The contributions from all selected source categories are pooled before division. Start times are averaged on a 24-hour circle, so two start times close to midnight also average to a time close to midnight. The end time is the average start time plus the average duration of use. The `usage_profile_variable_descript` sheet specifies the aggregation rule for each parameter.

**Missing source values.** Exclude a missing value from both the numerator and denominator of its mean. Include an explicit zero with its valid weight. If entries with usable values account for 80 units out of 100 units of known weight, coverage is 80%. If the weight itself is unknown, the affected area share is reported separately. Coverage therefore describes the share of known weight and corresponds to an area share only for weights based on area alone. See `Abdeckung` for coverage and `parameter_status` for the calculation rule and source status. The complete V3 input sheets include flagged means based on partial coverage and values based on reference assumptions.

**Humidity classes.** The codes 0 (no requirement), 1 (with tolerance) and 2 (without tolerance) are categories. For each building profile, sum the weights by class across all recorded envelope zones. The weight is area × days of use × hours of use × source category weight. The highest-weighted class is used in both area variants. Where a recorded envelope zone has an unknown class or use schedule, the calculation checks whether the missing weight could change the ranking. A tie or an uncertain ranking leaves the class unresolved. In V3 the class is unambiguous for all 108 profiles. Zones outside the envelope and unallocated areas carry no weight in the selection. The `humidity_distribution` sheet reports class weights, shares, counts and the selected class.

## 5. Derive annual totals and thermal power

**Heat gains.** In each zone, multiply daily heat gains in Wh/(m²·day) by the applicable number of days per year. Sum the annual values across zones using the zone floor-area shares and the source category weights. The result in `annual_integrals` is expressed in Wh/(m²·year). This order preserves the link between each zone's daily gains and its usage schedule. The `people` and `devices` totals already include residential and non-domestic gains for each component. Residential lighting is reported separately. For a building with 1,000 m² on the matching area basis, 8,000 Wh/(m²·year) corresponds to 8,000 kWh/year.

**Time.** An annual time integral in hours per year sums the daily time windows multiplied by the applicable days, zone floor-area shares and source category weights. Heating, ventilation and cooling windows describe when those services are available under the reference schedule. Actual equipment runtime and load profiles require system and operating data.

**Thermal power.** The annual average in `power_parameters` is annual heat gains divided by 8,760 hours in the 2026 reference year. The equivalent power during use is annual heat gains divided by the area-weighted hours of use. To derive effective sensible watts per person, first divide each zone's annual occupant heat gains by the sensible heat output assumed for a person in that zone. This gives equivalent person-hours. At building level, sum the weighted occupant gains and weighted person-hours separately and divide the two totals. Electrical connected load and total lighting or building-services electricity demand require their own calculations.

## 6. Use the workbook and interpret its results

- Select **`usage_profiles`** for models based on the total floor area, including residential and parking areas, and **`usage_profiles_thermal`** for models based on the energy reference area. Both sheets contain 108 profile IDs, six identifier columns and 28 parameter columns. Match the profile using `ID_HK_UK_Enob_long`.
- **`Blattübersicht`** is the workbook's German sheet guide. The [English workbook guide](WORKBOOK_GUIDE.md) explains the exact worksheet names and data fields. In the `Flächenbasis` column, `Gesamtflaeche` denotes total floor area and `Thermische_Flaeche` denotes the EBF basis. The humidity distribution and floor-area breakdown are shared across the two variants.
- **Scope and limitations.** Applicability depends on how representative the statistical zone mix is, the extent of unallocated area, the assumptions for residential and proxy profiles, and the availability of actual operating data. Detailed system, humidity, comfort or peak-load calculations require inputs for the specific building and its zones.

For V3, the inputs were cross-checked against the standard's detailed profiles, the floor-area and weighting rules were verified, and the published tables were compared with the reproducible Python output. The checks covered the completeness of both input variants and the validity of the humidity codes. The simulation results in the paper describe the original methodological evaluation. V3 has not undergone a new individual-building simulation.

[Repository overview and downloads](../README.md) · [Decisions and effects of the V2-to-V3 update](CHANGES_FROM_V2.md)
