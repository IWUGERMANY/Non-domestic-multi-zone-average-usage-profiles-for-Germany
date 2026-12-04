# Mittlere Nutzungsprofile für Nichtwohngebäude in Deutschland – V3

[English repository overview](../../README.md)

Die Arbeitsmappe enthält **108 Gebäudeprofile mit jeweils 28 Nutzungsparametern** für vereinfachte Gebäudemodelle. MZA verdichtet statistische Zonenzusammensetzungen zu typischen Nutzungsrandbedingungen je Gebäudekategorie, etwa Nutzungszeiten, Solltemperaturen und interne Wärmegewinne. V3 verwendet die DIN/TS 18599-10:2025-10 und behält die Profil-IDs und Parameterspalten der veröffentlichten V2 bei.

**[Excel-Datei herunterladen](../../Non-domestic-multi-zone-average-usage-profiles-for-Germany_V3.xlsx)**

Das dritte Blatt **`Blattübersicht`** erklärt jedes Tabellenblatt einschließlich Einheiten, Flächenbezug und Verwendung. Für die Modellübernahme ist die passende Flächenbasis maßgeblich.

| Tabellenblatt | Flächenbezug |
|---|---|
| `usage_profiles` | Gesamtfläche der Zonierung einschließlich Wohn- und Parkflächen. |
| `usage_profiles_thermal` | Thermisch konditionierte Fläche (Energiebezugsfläche, EBF). V3 nähert sie über die Gesamtfläche abzüglich der dokumentierten Flächen außerhalb der thermischen Hülle an. |

Die Gebäude-ID steht in `ID_HK_UK_Enob_long`. Die Tabellen verwenden dieselbe ID und dieselbe Spaltenreihenfolge. In den Detailtabellen steht `Gesamtflaeche` für die Gesamtfläche und `Thermische_Flaeche` für den EBF-Bezug. Die Datei enthält zusätzlich das Parameterwörterbuch, Jahresintegrale, thermische Leistungskennwerte, die gemeinsame Feuchteverteilung und Angaben zur Abdeckung.

**Seit V2** wurden die Nutzungsrandbedingungen auf den Datenstand 2025 umgestellt und die Zonenanteile präzisiert. Wohnanteile sind einbezogen. Für Feuchte gilt jetzt die häufigste gewichtete Klasse innerhalb der thermischen Hülle. Fehlende Zoneneingaben werden bei Mittelwerten über die Abdeckung sichtbar. Das Profil „Sonstiges Nichtwohngebäude“ ist als synthetisches Ersatzprofil gekennzeichnet.

[Aktuelle Gesamtmethodik](METHODIK.md) · [Entscheidungen und Änderungen gegenüber V2](AENDERUNGEN_GEGENUEBER_V2.md) · [Versionsbeschreibung](RELEASE_NOTES.md)

## Ursprung und Zitierhinweis

Die Zonierungen gehen auf BBSR-Online-Publikation 37/2021 zurück. Die ursprüngliche MZA-Fassung verbindet diese Daten mit der Gebäudetypologie EnOB:dataNWG. Der Methodenbeitrag vergleicht Einzonen- und Mehrzonenmodelle für 33 repräsentative deutsche Nichtwohngebäudetypen. Die Modellstudie gehört zur ursprünglichen Fassung. Für V3 wurden die Eingaben, Aggregation und veröffentlichten Tabellen rechnerisch geprüft. [BBSR-Studie](https://www.bbsr.bund.de/BBSR/DE/veroeffentlichungen/bbsr-online/2021/bbsr-online-37-2021.html) · [Ursprüngliches MZA-Repository](https://github.com/IWUGERMANY/Non-domestic-multi-zone-average-usage-profiles-for-Germany)

Christian Karczewski, Julian Bischof und Michael Hörner (2024). *Evaluating non-domestic building stock simulation based on single-zone models with multi-zone average usage profiles*. eceee Summer Study Proceedings, Beitrag 8-068-24, S. 991–1000. Bei Verwendung der Arbeitsmappe bitte zusätzlich die konkrete Datenversion **V3 vom 04.12.2026** angeben. [Beitrag](https://www.researchgate.net/publication/381440367_Evaluating_non-domestic_building_stock_simulation_based_on_single-zone_models_with_multi-zone_average_usage_profiles)
