# Methodik der Mehrzonenmittelwerte (MZA)

Datenstand V3 vom 04.12.2026 · Rechenreferenz MZA-17

## Zweck und Grundlage

MZA ordnet einem Gebäudetyp ein mittleres Nutzungsprofil zu. Das Profil bündelt die Randbedingungen typischer Zonen wie Büros, Flure, Kantinen und Wohnungen. Es dient beispielsweise als Eingabe für Einzonen- und Bestandsmodelle, wenn eine belastbare Zonierung der einzelnen Gebäude fehlt. Das Profil beschreibt eine typische Mischung und bildet weder die räumliche Trennung der Zonen noch deren gleichzeitige Lastspitzen ab.

Die ursprüngliche Methode leitet die Gewichtung an einem Beispiel für die Wärmeübertragung durch Außenwände her. Wenn die U-Werte gleich sind und die Außenwandfläche einer Zone proportional zu ihrem Bodenflächenanteil ist, lässt sich die Summe der zonenweisen Transmissionsbeiträge mit einer mittleren Nutzungsdauer und einer nach Fläche und Zeit gewichteten Innentemperatur ausdrücken. Für die übrigen Parameter des DIN-Rechenverfahrens wählt die Methode die Gewichtung fachlich nach dem jeweiligen Flächen- und Zeitbezug. Die Herleitung und die Gewichtsmatrix stehen auf S. 993–995. [Karczewski, Bischof und Hörner (2024), Beitrag 8-068-24](https://www.researchgate.net/publication/381440367_Evaluating_non-domestic_building_stock_simulation_based_on_single-zone_models_with_multi-zone_average_usage_profiles)

Die Studie verglich für 33 repräsentative Nichtwohngebäudetypen das Mehrzonen-Referenzmodell **M**, Einzonenmodelle **S** mit je einer vorherrschenden Nutzung und das Einzonenmodell **S+** mit MZA-Profil. S+ verringerte in diesem Vergleich die Streuung gegenüber der Auswahl einer einzelnen Nutzung. Im Mittel unterschätzte S+ gegenüber M den Nutzenergiebedarf für Heizung um 13 %, für Kühlung um 12 % und für Beleuchtung um 1 %. Einzelne Gebäudetypen wichen stärker ab. Diese Ergebnisse beziehen sich auf die damaligen Profile, Gebäude und Simulationsannahmen. Die Prüfungen der V3 werden unten beschrieben. [Modellvergleich im Paper, S. 995–999](https://www.researchgate.net/publication/381440367_Evaluating_non-domestic_building_stock_simulation_based_on_single-zone_models_with_multi-zone_average_usage_profiles)

## 1. Zonierungsstatistik und Nutzungsrandbedingungen zusammenführen

| Eingabe | Verwendung |
|---|---|
| BBSR-Zonierungsstatistik | Liefert Flächenanteile typischer Nutzungen innerhalb von Nichtwohngebäuden, Gebäudezahlen zur Mischung von Quellkategorien und Kennzeichen zur thermischen Hülle. Die ursprüngliche README nennt 5.690 Energieausweise und 84 Quellkategorien für die Zuordnung. |
| Typologie EnOB:dataNWG | Liefert die Zielkategorien der MZA. Die ursprüngliche Auswertung umfasst elf Haupt- und 96 Unterkategorien. V3 liefert zusätzlich einen verwendbaren Sammeltyp für „Sonstiges Nichtwohngebäude“. |
| DIN/TS 18599-10:2025-10 | Liefert 43 Nichtwohnprofile aus Tabellen 6 und 7 und Anhang A sowie die Wohnrandbedingungen für EFH und MFH aus Tabelle 5. Die Zuordnung von Zonen zu Normprofilen erfolgt nach der Nutzung, auch bei geänderten Profilnummern. |
| Ergänzende Projektannahmen | Vervollständigen anwendungsbezogene Angaben für Wohnzonen, lösen die Zeitvererbung auf und definieren den Referenzfall für Lüftungsregelung, Parken und Ersatzprofile. |

[BBSR-Studie 37/2021](https://www.bbsr.bund.de/BBSR/DE/veroeffentlichungen/bbsr-online/2021/bbsr-online-37-2021.html) · [Ursprüngliches MZA-Repository](https://github.com/IWUGERMANY/Non-domestic-multi-zone-average-usage-profiles-for-Germany) · [DIN/TS 18599-10:2025-10](https://www.dinmedia.de/de/vornorm/din-ts-18599-10/389788970)

Nutzungsrandbedingungen sind Eingaben für die Energiebilanz. Dazu zählen Nutzungsbeginn, tägliche Dauer und jährliche Nutzungstage, Heizungs- und Lüftungszeiten, Solltemperaturen, Beleuchtungsstärke in lx, Mindestaußenluftstrom und sensible Tageswärme durch Personen und Geräte. Die allgemeinen Nichtwohnwerte der Übersicht werden mit den Detailprofilen abgeglichen. Eine belegte und allgemein anwendbare Ergänzung ist die Heizungsabsenkung von 0 K für Pflegeflure aus A.41. Anlagen- und aufgabenspezifische Detailangaben gelten nur in ihrem jeweiligen Anwendungsfall.

## 2. Gebäudemischung und Bezugsfläche bestimmen

**Gesamtfläche** ist die gesamte Bezugsfläche der Zonierung einschließlich Wohnen und Parken. **Energiebezugsfläche (EBF)** bezeichnet in dieser Dokumentation den Modellbezug auf die thermisch konditionierte Fläche. Die **thermische Hülle** ist die räumliche Abgrenzung, mit der V3 den EBF-Bezug aus der Quelle ableitet. Für ein konkretes Gebäude richtet sich die EBF nach der thermisch konditionierten Fläche des Modells. Die V3-Profile verwenden dafür eine statistische Näherung.

1. Einer Zielkategorie werden die fachlich passenden Quellkategorien zugeordnet. Sind mehrere Quellen zugelassen, richten sich ihre Mischgewichte im Regelfall nach der jeweiligen Gebäudezahl der Stichprobe. Das sind keine bundesweiten Flächenanteile. Eindeutige Überschneidungen werden bei der Auswahl berücksichtigt. `HK_UK_3-3` verwendet eine nichtstationäre Quelle als Ersatz für teilstationäre Versorgung. Für `HK_UK_12-0` fließt jede der elf Hauptkategorien mit 1/11 in die Zonenmischung ein.
2. Die Rechnung verwendet die präzisen Zonenanteile. Wohn- und Parkanteile bleiben im Gesamtflächenbezug enthalten. Unzugeordnete Restflächen bleiben im Flächenbezug sichtbar und erhalten kein fiktives Zonenprofil.
3. Für die Fassung mit EBF-Bezug werden dokumentierte Anteile außerhalb der thermischen Hülle anhand des Quellenkennzeichens `P = 0` entfernt. Für eine Quellkategorie mit diesem Außenanteil *p* werden die verbleibenden Zonenanteile durch *1 − p* geteilt. Bei 100 m² Gesamtfläche, 10 m² dokumentierter Fläche außerhalb der Hülle und 5 m² unzugeordnetem Rest beträgt die rechnerische EBF 90 m². Davon sind 85 m² ausdrücklich als Hüllzonen erfasst. Bei den übrigen 5 m² sind Nutzung und thermische Konditionierung unbekannt. Das Blatt `Flaechenbezug` zeigt diese Größen als Anteile der Gesamtfläche.

Eine **Hüllzone** ist eine in der Zonierungsquelle als innerhalb der thermischen Hülle ausgewiesene Zone. Die Versorgung durch die Heizung oder Lüftung wird im konkreten Modell festgelegt. Parkprofile 34 und 35 gelten im MZA-Referenzfall als unbeheizt. In der jährlichen Heizbilanz tragen sie deshalb null Heizstunden bei. Für Heizzeiten, Heizsolltemperatur und Heizungsabsenkung haben sie kein Gewicht. Beleuchtungs- und andere anwendbare Nutzungsrandbedingungen können im Gesamtflächenprofil weiterhin eingehen.

## 3. Zonenparameter für den Referenzfall aufbereiten

**Betriebszeiten.** Zeitangaben für Nichtwohn-WCs (16), sonstige Nebenflächen (18), Verkehrsflächen (19), Lager-/Technik-/Archivflächen (20) und Pflegeflure (41) werden gemäß dem jeweils vorgesehenen Normverweis aus der bedienten Nutzung abgeleitet. Ist eine Zuordnung eindeutig belegt, übernimmt die Nebenfläche die vorgesehenen Zeiten dieser Nutzung gemeinsam. Gibt es mehrere geeignete Elternzonen, wird die Nebenfläche proportional zu deren Flächen geteilt. Jede Teilzone übernimmt die Zeiten ihrer Elternzone und behält die übrigen Parameter der Nebenfläche. Pflegeflure folgen vorrangig Bettenzimmern und ersatzweise dem vorhandenen klinischen Nutzungskreis.

**Wohnen.** Die tägliche Gesamtwärme aus Tabelle 5 beträgt im Referenzansatz 45 Wh/(m²·d) für EFH und 90 Wh/(m²·d) für MFH. Das Wohnszenario setzt zwei Personen auf 160 m² im EFH beziehungsweise auf 80 m² je MFH-Wohnung an. Pro Person und Tag werden 13,2 h Anwesenheit angenommen, davon 8 h Schlaf zu 50 W und 5,2 h wache, überwiegend sitzende Anwesenheit zu 65 W. Daraus ergeben sich 738 Wh sensible Wärme pro Person und Tag. Für Wohnbeleuchtung liefert das Hotelzimmer eine Nutzungsanalogie. Der Ansatz von rund 2,91 W/m² über 843 h/a ergibt rund 2,45 kWh/(m²·a). Der verbleibende Anteil der Wohnwärme wird Geräten zugeordnet. Die Aufteilung hält die aus Tabelle 5 übernommene Summe ein. Sie beruht auf Projektannahmen zur Belegung, Wohnfläche, Beleuchtung und zum Kalender, etwa 212 Tage für Heizung und heizzeitbezogene Lüftung. [Passipedia zur Anwesenheit](https://passipedia.de/planung/energieeffizienz_ist_berechenbar/energiebilanzen_mit_dem_phpp/interne_waermequellen_in_abhaengigkeit_von_der_wohnflaeche#personen) · [IDAE zur sensiblen Personenwärme](https://idae.es/en/news/thermal-wellbeing-climate-controlled-environment) · [DIN/TS 18599-4:2025-10](https://www.dinmedia.de/de/vornorm/din-ts-18599-4/389751575)

**Lüftung.** Der allgemeine Referenzfall verwendet `Vd_A` als Mindestaußenluftstrom und setzt `c_RLT = 0` sowie `F_RLT = 1` für die Rechnung ohne Abschlag durch Bedarfsführung. `Vd_A_Geb` wird aus den belegten Quellwerten als Teilmittelwert mit Abdeckung bereitgestellt. Spezifische Anlagenparameter können für ein konkretes Lüftungskonzept separat angesetzt werden. [DIN/TS 18599-7:2025-10, Gl. 14 und Tabelle 12](https://www.dinmedia.de/de/vornorm/din-ts-18599-7/390215105)

## 4. Gebäudewerte berechnen

Für quantitative Parameter nutzt MZA die drei folgenden Gewichte. Der Zonenflächenanteil gilt jeweils auf der gewählten Flächenbasis. Hinzu kommt das Mischgewicht der Quellkategorie.

| Gewicht | Bildung und Zweck |
|---|---|
| `wa` | Zonenflächenanteil. Für Parameter, deren Gewicht sich allein aus der Fläche ergibt, beispielsweise der flächenbezogene Mindestaußenluftstrom `Vd_A`. |
| `wda` | Zonenflächenanteil × Nutzungstage pro Jahr. Für Größen mit Bezug zum Nutzungstag, etwa Tageswärme oder tägliche Nutzungsdauer. |
| `wha` | Zonenflächenanteil × Nutzungstage pro Jahr × Nutzungsstunden pro Tag. Unter anderem für die Beleuchtungsstärke, die Kühlsolltemperatur und die deskriptiven jährlichen Nutzungstage. |

Das arithmetische Mittel summiert über die ausgewählten Zonen die Produkte aus bekanntem Wert und gültigem Gewicht und teilt durch die Summe derselben Gewichte. Die Summen werden über die beteiligten Quellkategorien gemeinsam gebildet. Für Nutzungsbeginn gilt der 24-Stunden-Kreis, damit etwa zwei Startzeiten nahe Mitternacht auch zusammen nahe Mitternacht bleiben. Das Ende ergibt sich aus Beginn und mittlerer Nutzungsdauer. Das Blatt `usage_profile_variable_descript` dokumentiert die konkrete Aggregation je Parameter.

**Fehlende Quellwerte.** Fehlt ein anwendbarer Zahlenwert, entfällt der Beitrag bei diesem Mittel aus Zähler und Nenner. Eine belegte Null zählt mit ihrem Gewicht. Bei bekannten Gewichten von 80 für belegte und 20 für unbelegte Werte beträgt die Abdeckung 80 %. Ist das Gewicht selbst unbekannt, wird der betroffene Flächenanteil separat ausgewiesen. Abdeckung bezieht sich deshalb auf die bekannte Gewichtsgrundlage und entspricht nur bei reinem Flächengewicht einem Flächenanteil. `Abdeckung` dokumentiert die Gewichtsabdeckung, `parameter_status` zusätzlich Regel und Quellenstatus. Die vollständigen Eingabetabellen der V3 enthalten auch gekennzeichnete Teilmittelwerte und Referenzannahmen.

**Feuchteklassen.** Die Codes 0 (keine Anforderung), 1 (mit Toleranz) und 2 (ohne Toleranz) beschreiben Kategorien. Pro Gebäudeprofil wird das Gewicht Fläche × Nutzungstage × Nutzungsstunden × Quellkategoriegewicht je Klasse über die erfassten Hüllzonen summiert. Die Klasse mit dem größten Gewicht wird ausgewählt und in beiden Flächenfassungen verwendet. Liegt bei erfassten Hüllzonen eine unbekannte Klasse oder Nutzungszeit vor, wird geprüft, ob das fehlende Gewicht die Rangfolge ändern könnte. Bei Gleichstand oder ungesicherter Rangfolge bleibt die Entscheidung offen. In V3 ist sie für alle 108 Profile eindeutig. Außerhalb der Hülle liegende Zonen und unzugeordnete Restflächen bekommen kein Stimmgewicht. Gewichte, Klassenanteile, Häufigkeiten und die Entscheidung stehen in `humidity_distribution`.

## 5. Jahresintegrale und thermische Leistungen ableiten

**Wärme.** Für jede Zone wird die Tageswärme in Wh/(m²·d) mit den anwendbaren Tagen pro Jahr multipliziert. Anschließend werden die zonenweisen Jahreswerte mit Zonenflächenanteil und Quellkategoriegewicht aufsummiert. Das Ergebnis in `annual_integrals` hat die Einheit Wh/(m²·a). Durch diese Reihenfolge bleibt erhalten, welche Tageswärme zu welcher Nutzungsdauer gehört. Die Gesamtkomponenten `people` und `devices` enthalten die jeweiligen Wohn- und Nichtwohnanteile bereits. Wohnbeleuchtung wird separat ausgewiesen. Ein Ergebnis von 8.000 Wh/(m²·a) entspricht bei 1.000 m² auf derselben Flächenbasis 8.000 kWh/a.

**Zeit.** Ein Jahreszeitintegral in h/a summiert tägliche Zeitfenster multipliziert mit den zugehörigen Tagen, Zonenflächenanteilen und Quellkategoriegewichten. Heizungs-, Lüftungs- oder Kühlfenster beschreiben die zeitliche Verfügbarkeit im Referenzkalender. Gemessene Laufstunden oder Lastverläufe benötigen Anlagen- und Betriebsdaten.

**Leistung.** In `power_parameters` ergibt sich das thermische Jahresmittel aus der Jahreswärme geteilt durch 8.760 h im Referenzjahr 2026. Das Nutzungsäquivalent teilt die Jahreswärme durch die flächengewichteten Nutzungsstunden. Für die effektive sensible Leistung in W/Person werden zuerst aus der zonenweisen Personenwärme und der jeweiligen sensiblen Quellenleistung äquivalente Personenstunden ermittelt. Auf Gebäudeebene werden die Personen-Jahreswärme und diese Personenstunden jeweils gewichtet summiert und anschließend dividiert. Elektrische Anschlussleistung und der vollständige Beleuchtungs- oder Anlagenstrom benötigen eine eigene Berechnung.

## 6. Arbeitsmappe nutzen und Ergebnisse prüfen

- **`usage_profiles`** für Modelle mit Bezug auf die Gesamtfläche einschließlich Wohnen und Parken wählen, **`usage_profiles_thermal`** für Modelle mit Bezug auf die Energiebezugsfläche. In beiden Blättern stehen 108 Profil-IDs mit sechs Identifikations- und 28 Parameterspalten. Übernommen wird das Profil anhand der ID `ID_HK_UK_Enob_long`.
- **`Blattübersicht`** ist der Wegweiser innerhalb der Arbeitsmappe. In der Spalte `Flächenbasis` steht `Gesamtflaeche` für die Gesamtfläche und `Thermische_Flaeche` für den EBF-Bezug. Die gemeinsame Feuchteverteilung und Flächenbilanz stehen einmal je Profil zur Verfügung.
- **Anwendungsgrenzen** sind vor allem die Repräsentativität der statistischen Zonierung, unbekannte Restflächen, die Referenzannahmen für Wohn- und Ersatzprofile und fehlende gebäudespezifische Betriebsdaten. Für eine detaillierte Anlagen-, Feuchte-, Komfort- oder Spitzenlastberechnung werden passende Angaben zum Gebäude und seinen Zonen benötigt.

Für V3 wurden die Eingaben mit den Normdetailprofilen abgeglichen, die Flächen- und Gewichtsgrundlagen geprüft und die veröffentlichten Tabellen mit dem reproduzierbaren Python-Rechenstand verglichen. Dazu gehören die Vollständigkeit beider Eingabevarianten und die gültigen Feuchtecodes. Die Simulationsbefunde des Papers dokumentieren den ursprünglichen Methodenvergleich. Für V3 wurde keine neue Simulation eines Einzelgebäudes durchgeführt.

[Arbeitsmappe und Einstieg](README.md) · [Entscheidungen und Auswirkungen von V2 zu V3](AENDERUNGEN_GEGENUEBER_V2.md)
