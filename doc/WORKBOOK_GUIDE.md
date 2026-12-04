# V3 workbook guide

[Download the workbook](../Non-domestic-multi-zone-average-usage-profiles-for-Germany_V3.xlsx?raw=true) · [Methodology](METHODOLOGY.md) · [V3 also described in German](de/README.md)

1. Select the input sheet that matches your model's area basis. Use `usage_profiles` for total floor area, including residential and parking areas, or `usage_profiles_thermal` for the thermally conditioned floor area, also called the energy reference area (EBF). V3 estimates EBF as total floor area less documented area outside the thermal envelope. Unallocated area stays in the denominator.
2. Select the building category using `ID_HK_UK_Enob_long`. `Bez_HK_Enob_Eng` and `Bez_UK_Enob_Eng` give the main and subcategory names in English. `HK_UK_12-0` is a synthetic profile for “Other non-domestic buildings”, and `HK_UK_3-3` uses a proxy for partial inpatient care.
3. For detailed sheets with an area-basis column (`Flächenbasis`), select `Gesamtflaeche` for total floor area or `Thermische_Flaeche` for the EBF basis. `humidity_distribution` and `Flaechenbezug` are shared across both variants.

## Worksheet directory

| Worksheet | Contents and use |
|---|---|
| `usage_profiles` | Model inputs on the total-floor-area basis. Contains 108 building profiles with six identifier columns and 28 usage parameters. Units depend on the parameter and include hours, lux, temperatures, dimensionless factors, m³/(h·m²) and Wh/(m²·day). The humidity class comes from the shared envelope-zone calculation. |
| `usage_profiles_thermal` | The same profile IDs, columns and units on an EBF basis. Documented areas outside the envelope are excluded from the contributions and reference area. Model-specific heating and ventilation provision are determined separately. |
| `Blattübersicht` | The German worksheet guide, including examples for annual totals and thermal power. The first two sheets remain the model input sheets. |
| `usage_profile_variable_descript` | The data dictionary shared across both area variants. `English Label` gives the English parameter name and `Unit`, `Aggregation` and `Interpretation` describe the unit and how to read the result. |
| `annual_integrals` | Annual energy and time totals on the area basis identified in each row. Heat gains are in Wh/(m²·year) and weighted time windows are in hours per year. The humidity shares in both variants use recorded zones inside the thermal envelope. |
| `power_parameters` | Annual average and usage-equivalent thermal power in W/m², equivalent person-hours per m² per year, effective sensible heat output in W/person, and area-weighted hours of use. For W/m² the area basis is given per row. |
| `Abdeckung` | Coverage of means calculated from available inputs and information on heating and ventilation treatment, by area basis. Coverage measures how much of the known weight was used. The weighting can include days and hours of use in addition to floor area. Unheated parking is excluded from the heating averages. |
| `parameter_status` | Calculation status, coverage, weighting group, method and missing source profiles by parameter and area basis. The data dictionary gives the units of the underlying parameters. |
| `humidity_distribution` | Representative humidity class, class weights and shares, source-zone frequencies, and diagnostic values for missing inputs. Uses only recorded zones inside the thermal envelope and applies to both area variants. |
| `Flaechenbezug` | Breakdown of the recorded area, the areas inside and outside the thermal envelope, the estimated EBF and the unallocated remainder. Percentages use the total floor area as their denominator. The estimated EBF can exceed the recorded area inside the envelope because it includes unallocated area. |

## Read annual totals and power values

- **Annual heat gains.** Each zone's daily heat gains are multiplied by its applicable days of use before the weighted zone contributions are summed. For a building with 1,000 m² on the matching area basis, 8,000 Wh/(m²·year) corresponds to 8,000 kWh/year.
- **Heat-gain components.** `people_Wh_m2_a` and `devices_Wh_m2_a` already include residential and non-domestic gains for the corresponding component. Use the separate residential and non-domestic fields to identify those contributions. Residential lighting is reported separately.
- **Annual time windows.** These are weighted hours per year based on the applicable usage or system schedules. For example, the heating window describes when heating is available in the reference calendar. Actual equipment runtime requires operating data.
- **Annual average power (W/m²).** Divide annual heat gains by all hours in the reference year, 8,760 hours in 2026.
- **Equivalent power during use (W/m²).** Divide annual heat gains by the area-weighted zone hours of use. This gives an equivalent thermal power. Coincident peaks and electrical connected load require a separate calculation.
- **Effective sensible heat output (W/person).** Divide annual occupant heat gains by the equivalent person-hours inferred from the heat balance. Person-hours calculated in this way describe the reference model. Measured occupancy requires separate data.

## Key German labels in the detailed tables

| Workbook label | Meaning |
|---|---|
| `Profil-ID` | Building profile identifier |
| `Flächenbasis` | Reference floor area |
| `Vor Ergänzungsregeln` | Value before supplementary calculation rules |
| `MZA-Wert` | Final MZA value |
| `Gewichtsgrundlage` | Weighting basis |
| `Abdeckung des bekannten Gewichts` | Share of known weight used in the mean. For example, 64% means that 64% of the known applicable weight contributed. |
| `Bekanntes Beitragsgewicht` / `Gesamtes bekanntes Gewicht` | Known weight with a usable value / total known applicable weight |
| `Flächenanteil mit unbestimmtem Gewicht` | Area share for which the weight could not be calculated |
| `Offene Zonenprofile` / `Geltungsbereich` | Zone profiles with missing inputs / scope of application |
| `Nicht beheizter Parkanteil auf dieser Flächenbasis` | Unheated parking share on this area basis |
| `Feuchte` | Humidity requirement. Code 0 = no requirement, 1 = with tolerance, 2 = without tolerance. |
| `Restflächengewicht (nur zur Information)` | Diagnostic weight for unallocated floor area. It is excluded from the humidity class selection. |
| `Erfasster Flächenanteil auf Hüllflächenbasis` | Recorded area share on the thermal-envelope basis |
| `Erfasste Gesamtfläche` / `Erfasste Fläche in der Hülle` | Recorded total area / recorded area inside the thermal envelope |
| `Fläche außerhalb der Hülle` | Documented area outside the thermal envelope |
| `Thermischer Bezugsanteil` | Estimated EBF as a share of total floor area |
| `Unzugeordneter Rest` | Unallocated remainder |
