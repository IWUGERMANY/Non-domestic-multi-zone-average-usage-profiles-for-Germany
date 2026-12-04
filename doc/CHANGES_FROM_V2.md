# Changes from V2 to V3

[Deutsch](de/AENDERUNGEN_GEGENUEBER_V2.md) · [Repository overview and downloads](../README.md)

V3 retains the 108 profile IDs and 28 usage parameters of the published V2. The values have been recalculated using updated zone inputs and more precise floor-area shares. This document explains what changed, why it changed and how the changes affect use of the workbook. The [current methodology](METHODOLOGY.md) sets out the full calculation and its basis in the eceee paper.

## 1. Update the standard and complete the residential profiles

**Previous approach.** V2 used the historical MZA input data. A building profile reflects the usage assumptions for its constituent zones. Those assumptions cover when and how often the zones are used, heating and cooling setpoints, illuminance, minimum outdoor airflow and daily heat gains from occupants and equipment. A mixed-use building with dwellings needs a common basis for interpreting both residential and non-domestic inputs. Some residential inputs were missing from the earlier dataset.

**V3 approach.** The 43 non-domestic uses are mapped by function to Tables 6 and 7 and Annex A of DIN/TS 18599-10:2025-10, accounting for changes in profile numbering. Residential zones use Table 5 for single-family houses and multifamily dwellings, supplemented by documented project assumptions. The summary and detailed profiles were cross-checked for consistency and applicability. This allowed V3 to use the 0 K heating setback specified for nursing ward corridors in Annex A.41. General illuminance values come from the summary table. Detailed values for specific visual tasks apply under the conditions of those tasks. [DIN/TS 18599-10:2025-10](https://www.dinmedia.de/de/vornorm/din-ts-18599-10/389788970)

**Effect on the workbook.** Both input sheets contain recalculated parameters, including `E_m` (illuminance in lux), `Vd_A` (minimum outdoor airflow per m²) and `q_I_p` (daily occupant heat gains). The `usage_profile_variable_descript` sheet explains the parameters, units and aggregation rules.

Using more precise zone shares exposed 88 incomplete output cells in an interim run. These were the same 11 parameters in eight building profiles with residential floor area. They comprised nine fields covering lighting, geometry and daylight or night-time hours, plus annual system operating days and minimum outdoor airflow. Finer rounding alone could only expose the gaps. To fill them, coherent lighting, calendar and ventilation assumptions were added to the residential profiles.

## 2. Use precise zone shares, remove duplicates and refine the category mapping

**Rounding erased small zones.** The source percentages previously used in the calculation had been rounded to one decimal place. This caused 62 positive shares to be read as zero, including three residential entries. V3 uses the full-precision values from the zoning database. Display rounding can still be applied while small zones retain their contributions in the calculation. Unallocated floor area receives no assumed usage profile. Distributing it across the observed zones would assume the same mix for the missing area and conceal the gap in the source allocation.

**Two canteen shares were listed twice.** The BBSR zoning data list “Canteen” twice with the same share in each of two categories, rehabilitation, spa treatment and convalescence (KAT4.3) and rehabilitation (KAT4.4). The pairs are already present in the published report, in Tables 41 and 42 on pp. 244 and 247. The frequencies, confidence intervals and full-precision shares also match within each pair. These are the only duplicate combinations of source category and zone use in the full table. V3 counts each already aggregated use once per source category. It removes the second entry in each pair, equivalent to about 0.927 and 1.854 percentage points respectively. The removed shares remain unallocated and the shares for the other zones are preserved. [BBSR study 37/2021, Tables 41 and 42](https://www.bbsr.bund.de/BBSR/DE/veroeffentlichungen/bbsr-online/2021/bbsr-online-37-2021.html)

**Some building categories overlapped.** BBSR source categories and MZA target categories have different definitions. Combining a broad source category with a more specific type it already covers can give that use too much weight. After reviewing the mapping, V3 uses a more targeted selection for five profiles. For example, subcategories 1.4 and 1.5 are no longer added separately to public administration, and the bank profile 1.6 is no longer given extra weight alongside the broader source 1.8. Hospital and spa treatment/convalescence profiles use the corresponding source categories 4.1 and 4.6 directly. These decisions are based on the documented category definitions. Checking for repeated individual buildings would require building identifiers. There is no reliable dedicated zone mix for partial inpatient care (`HK_UK_3-3)), so V3 uses the mix for non-inpatient care as a documented proxy.

**In the workbook.** `Flaechenbezug` shows the recorded and unallocated area shares and the denominator used for the area basis. The two profile sheets show the resulting building-level values.

## 3. Inherit schedules as a set and integrate heat gains zone by zone

**Ancillary-space schedules.** For certain ancillary zones the standard refers to the operating schedules of the spaces they serve. A toilet area, for instance, can serve several uses with different schedules. When several assignments are plausible, V3 divides the ancillary area in proportion to the corresponding main zones and assigns each part the applicable set of usage and operating schedules. The ancillary zone's own heat, lighting, ventilation and humidity parameters still apply. This keeps the relevant schedules and floor areas paired in the calculation. Nursing ward corridors use patient-room schedules where available and schedules from relevant clinical zones otherwise. [Schedule inheritance in the methodology](METHODOLOGY.md#3-prepare-zone-parameters-for-the-reference-case)

**Residential heat gains.** V3 preserves the total internal heat gains from the standard. It first derives occupants' sensible heat gains from floor area, occupancy and presence while asleep or awake. Hotel guest room lighting is used as a proxy for residential lighting. The remaining heat is attributed to equipment. The reference case is two people in a 160 m² single-family house or an 80 m² apartment in a multifamily building. The distinction reflects the fact that gains per m² change with dwelling size even at the same occupancy. The assumed areas can be reviewed if better building-stock data become available. [Residential assumptions and sources](METHODOLOGY.md#3-prepare-zone-parameters-for-the-reference-case)

**Annual totals and thermal power.** V2 reported daily heat gains and days of use as separate building-level values. Multiplying those means loses the link between each zone's heat gains and the number of days on which they apply. V3 multiplies the daily gains by the applicable days in each zone first, then sums the weighted contributions. `annual_integrals` reports annual heat gains in Wh/(m²·year) and similarly aggregated usage and operating windows in hours per year. `power_parameters` derives annual average and use-period equivalent thermal power in W/m², and sensible heat output in W/person. The occupant and equipment totals include both residential and non-domestic contributions. Residential lighting is reported separately. [Definitions and calculation](METHODOLOGY.md#5-derive-annual-totals-and-thermal-power)

## 4. Provide separate total-floor-area and energy-reference-area profiles

**Previous limitation.** Building models can use different reference areas. Parking can affect the lighting assumptions for the whole building even if it is outside the thermal envelope or unheated. A single profile for both applications would make it unclear whether parking contributions and parking floor area were included.

| Worksheet | Area basis and use |
|---|---|
| `usage_profiles` | Total floor area of the zoning dataset, including dwellings and parking. Select this sheet when the model uses that total area. |
| `usage_profiles_thermal` | Thermally conditioned floor area, referred to here as the energy reference area (EBF). V3 uses the available zoning data to estimate it. Documented areas outside the thermal envelope (`P = 0`) are excluded from both the zone contributions and the area denominator. Select this sheet when the model uses the EBF as its reference area. |

**Assumptions.** Envelope zones are recorded zones identified as being inside the thermal envelope. The estimated EBF equals total floor area less documented area outside the envelope. Unallocated floor area remains in the denominator even though its conditioning status is unknown. The recorded area inside the envelope can therefore differ from the estimated EBF. Parking zones are treated as unheated in the reference case regardless of their location relative to the envelope. They contribute zero to annual heating hours and are excluded from the averages for heating setpoints, setback and daily heating hours.

**Effect.** For each profile, `Flaechenbezug` reports the documented area outside the envelope, the recorded area inside it and the unallocated remainder. Of the 108 profiles, 26 differ in at least one numeric parameter between the two area variants. The largest change in minimum outdoor airflow `Vd_A` is approximately 0.061 m³/(h·m²). [How the reference areas are derived](METHODOLOGY.md#2-establish-the-building-mix-and-reference-floor-area)

## 5. Select valid humidity classes and report coverage of incomplete inputs

**Humidity.** V2 treated class codes 0, 1 and 2 as continuous values. All 107 comparable profiles therefore had fractional codes. With equal weights for classes 0 and 2, the arithmetic mean can even be exactly 1 although no zone belongs to class 1. Each number represents a requirement class. V3 sums the weight for each class using area × days of use × hours of use and the source category weights. The class with the highest total weight represents the building. Both area variants use only recorded zones inside the thermal envelope for this calculation. Unallocated area carries no vote. `humidity_distribution` reports the class weights and counts. The `Feuchte` column in both input sheets uses the same code, 0, 1 or 2. In V3, 55 profiles receive code 0 and 53 receive code 1.

**Missing quantitative inputs.** A blank entry in the standard can indicate that the parameter does not apply or that it applies only under particular design conditions. Replacing such entries with zero would shift the means. Where available data support a mean, V3 calculates it from those entries. `Abdeckung` shows the fraction of known weight used. For example, 80% coverage means that 80% of the known weight was used. The weighting can also include time, so that percentage need not equal the area share. `parameter_status` shows the calculation rule, status and missing sources. An explicitly documented zero remains a valid input.

**Mean values across source categories.** V2 first calculated a normalised mean within each source category and then combined the category means. Even where the sample building counts are equal, different usage schedules or levels of data coverage can give the categories different effective weights. In V3 the weighted contributions and their denominators are pooled before division. A category with less applicable area or less time of use therefore has less influence on that parameter.

**Minimum outdoor airflow.** The profiles are designed to be usable before the ventilation control strategy has been chosen. V3 uses the available minimum outdoor airflow `Vd_A`, sets `c_RLT = 0` and `F_RLT = 1`, and applies no reduction for demand control. `Vd_A_Geb` is reported as an average over the available source values. For a building with demand-controlled ventilation, use the appropriate system parameters in the building model. [DIN/TS 18599-7:2025-10, Equation 14 and Table 12](https://www.dinmedia.de/de/vornorm/din-ts-18599-7/390215105)

## 6. Provide a documented proxy for “Other non-domestic buildings”

V2 contained the ID `HK_UK_12-0` for “Other non-domestic buildings”, but its values were placeholders and there was no dedicated zone mix. A model using this ID therefore had no usable profile. V3 assigns each of the 11 main categories one eleventh of the zone mix and calculates the parameters, annual values and humidity class from those contributions. This is a project assumption for a catch-all category without its own building-stock data. The profile appears in both input sheets and is identified as synthetic in `Blattübersicht`.

## Size and drivers of the changes

The comparison matches the published V2 values to the V3 total-floor-area profiles by ID. The former placeholder `HK_UK_12-0` is excluded from the difference statistics.

| Parameter | Result and reason for the change |
|---|---|
| Illuminance `E_m` | The median increase across the 107 comparable profiles is **91 lx**. The office building profile increases from **303 to 417 lx**. With the V3 zoning and schedules held fixed, changing the non-domestic zone inputs alone raises the value from **296 to 417 lx**. For example, the zone value for cellular, shared and open-plan offices increases from 500 to 750 lx. |
| Daily occupant heat gains `q_I_p` | All 43 non-domestic zone values match between the historical input file and the updated standard. Differences at building level are therefore due to the mapping, floor areas, residential shares and time weighting. |
| Daily equipment heat gains `q_I_fac` | Nine non-domestic zone values change. The shared-office value, for example, rises from 43 to 70 Wh/(m²·day). The childcare building value increases from **36.79 to 43.29 Wh/(m²·day)**. Replacing the non-domestic values alone accounts for **+4.80 Wh/(m²·day)** compared with **+6.49 Wh/(m²·day)** from the combined update. |

## Find the results in the workbook

The first two sheets provide the inputs for building models. The third, `Blattübersicht`, explains the contents, reference area, units and purpose of every sheet in German. The same information is available in the [English workbook guide](WORKBOOK_GUIDE.md). `usage_profile_variable_descript` is the parameter dictionary. `annual_integrals` and `power_parameters` contain the annual and thermal power results. `Abdeckung`, `parameter_status`, `humidity_distribution` and `Flaechenbezug` show how gaps, classes and reference areas are handled. For detailed tables that contain both variants, use the `Flächenbasis` column to select the relevant rows.

[Repository overview and downloads](../README.md) · [Current methodology and references](METHODOLOGY.md)
