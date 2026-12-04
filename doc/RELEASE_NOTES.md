# V3 – Usage profiles based on DIN/TS 18599-10:2025

[Deutsch](de/RELEASE_NOTES.md)

V3 provides **108 complete building profiles** in one Excel workbook. `usage_profiles` uses total floor area, and `usage_profiles_thermal` uses the thermally conditioned floor area (energy reference area, EBF), estimated from the zoning data. The profile IDs and 28 existing parameter columns retain the V2 structure.

The third sheet, `Blattübersicht`, explains the worksheets, reference areas, units, annual totals and thermal power values in German. An [English workbook guide](WORKBOOK_GUIDE.md) is available.

- **Standard and zoning data.** The inputs have been updated to DIN/TS 18599-10:2025-10 and checked against the detailed profiles. Full-precision area shares retain even very small zones. Two duplicate canteen rows have been removed.
- **Residential areas and inherited schedules.** Residential zones are included in the building mix. Ancillary zones inherit the relevant schedules of the spaces they serve, keeping related usage and operating periods together in the calculation.
- **Humidity and heating.** The humidity code is the highest-weighted class among recorded zones inside the thermal envelope. Parking zones are treated as unheated in the reference case.
- **Heat gains and data coverage.** Direct annual totals and thermal power values complement the daily parameters. Means based on partial inputs report their weight coverage. “Other non-domestic buildings” uses a documented, equally weighted mix of the 11 main categories.

[Download the V3 workbook](../Non-domestic-multi-zone-average-usage-profiles-for-Germany_V3.xlsx?raw=true) · [Current methodology](METHODOLOGY.md) · [Changes from V2 to V3](CHANGES_FROM_V2.md)
