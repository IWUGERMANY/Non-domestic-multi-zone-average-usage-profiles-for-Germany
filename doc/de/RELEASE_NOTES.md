# V3 – Nutzungsprofile auf Basis DIN/TS 18599-10:2025

V3 stellt **108 vollständige Gebäudeprofile** in einer Excel-Datei bereit. `usage_profiles` verwendet die Gesamtfläche, `usage_profiles_thermal` die thermisch konditionierte Fläche (Energiebezugsfläche, EBF). V3 leitet die EBF näherungsweise aus der Zonierung ab. Profil-IDs und die 28 bisherigen Parameterspalten entsprechen der Struktur von V2.

Das dritte Blatt `Blattübersicht` erklärt Inhalt, Flächenbezug, Einheiten und Verwendung aller Arbeitsblätter einschließlich der Jahresintegrale und thermischen Leistungskennwerte.

- **Normdaten und Zonierung:** Die Eingaben wurden auf DIN/TS 18599-10:2025-10 aktualisiert und mit den Detailprofilen abgeglichen. Präzise Zonenanteile erhalten auch sehr kleine Nutzungen. Zwei doppelte Kantinenzeilen wurden entfernt.
- **Wohnanteile und Zeitvererbung:** Wohnzonen gehen in die Gebäudemischung ein. Nebenflächen übernehmen die vorgesehenen Zeiten ihrer bedienten Hauptnutzungen. Dadurch bleiben zusammengehörige Nutzungszeiten in der Rechnung erhalten.
- **Feuchte und Heizbezug:** Die Feuchteklasse ist der gewichtete Modalcode der erfassten Zonen innerhalb der thermischen Hülle. Parkzonen gelten im Standardfall als unbeheizt.
- **Wärme und Qualität:** Direkte Jahresintegrale und thermische Leistungskennwerte ergänzen die bisherigen Tagesparameter. Teilmittelwerte weisen ihre Gewichtsabdeckung aus. „Sonstiges Nichtwohngebäude“ verwendet einen gekennzeichneten, gleich gewichteten Mix der elf Hauptkategorieprofile.

[Excel-Datei](../../Non-domestic-multi-zone-average-usage-profiles-for-Germany_V3.xlsx) · [Aktuelle Gesamtmethodik](METHODIK.md) · [Entscheidungen und Änderungen gegenüber V2](AENDERUNGEN_GEGENUEBER_V2.md)
