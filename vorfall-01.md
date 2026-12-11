# Vorfall 01 – Bewässerung nach Regen

## 1. Angaben zum Vorfall

- **Datum:** 20. Oktober 2026
- **Ort:** Gartencenter, Aussenbereich 1
- **Nachbeobachtung:** 21. Oktober 2026
- **Beteiligte:** Mitarbeiterin, Controller (C1), Ventil (V1), Düsengruppe (D1)
- **Quelle:** `03_Regenvorfall.pdf`, Seite 1

## 2. Chronologischer Ablauf

| Datum | Uhrzeit | Ereignis | Informationsquelle |
| --- | --- | --- | --- |
| 20.10.2026 | ca. 17:25–17:45 | Es regnet im Aussenbereich. Die Regenmenge wird nicht gemessen. | Notiz der Mitarbeiterin |
| 20.10.2026 | 17:55 | Auf mehreren Topfoberflächen steht Wasser. Auf dem privaten Wetterbildschirm wird für die nächste Stunde ein weiterer Schauer angekündigt. Die Anzeige ist nicht mit C1 verbunden. Die Mitarbeiterin hält den bevorstehenden automatischen Bewässerungslauf für unnötig. | Notiz der Mitarbeiterin |
| 20.10.2026 | 18:00 | Controller C1 gibt automatisch den Befehl zum Öffnen von Ventil V1 aus. | Controller-Protokoll |
| 20.10.2026 | 18:03 | Die Mitarbeiterin beobachtet, dass die Düsen der Düsengruppe D1 Wasser in Wurzelnähe der Pflanzen sprühen. | Beobachtung der Mitarbeiterin |
| 20.10.2026 | 18:10 | Controller C1 gibt automatisch den Befehl zum Schliessen von Ventil V1 aus. | Controller-Protokoll |
| 21.10.2026 | morgens, genaue Uhrzeit unbekannt | Bei einem Rundgang sind einige der geprüften Töpfe noch auffällig nass. | Beobachtung der Mitarbeiterin |
| Später | Zeitpunkt unbekannt | Ein Protokollauszug wird aus Controller C1 gelesen. | Controller-Protokoll |

## 3. Technischer Protokollauszug

```text
2026-10-20 18:00 AUTOMATISCH V1=OEFFNEN
2026-10-20 18:10 AUTOMATISCH V1=SCHLIESSEN
```

Zwischen den beiden Steuerbefehlen liegen zehn Minuten. Das Protokoll dokumentiert Befehle an das Ventil, jedoch weder dessen tatsächliche Stellung noch die abgegebene Wassermenge. Es enthält keine Wetterangaben und keine Messwerte zur Feuchtigkeit in den Töpfen.

Die Abbildung auf Seite 1 zeigt den Wasserweg vom Wasseranschluss (W1) über das Ventil (V1) zur Düsengruppe (D1) sowie die Steuerbefehle von C1 an V1.

## 4. Beobachtungen und vermutete Auswirkungen

Die Mitarbeiterin vermutet eine übermässige Bewässerung und hält einen unnötigen Wasserverbrauch sowie mögliche Pflanzenschäden für denkbar. Diese Einschätzung ist nicht durch Messungen oder Untersuchungen bestätigt.

## 5. Offene Fragen und Datengrenzen

- Wie viel Regen fiel tatsächlich?
- Wie viel Wasser wurde bei der automatischen Bewässerung abgegeben?
- Wie hoch war die Feuchtigkeit in den Töpfen vor und nach der Bewässerung?
- Trat der angekündigte weitere Regenschauer tatsächlich ein?
- Entstanden Schäden an den Pflanzen oder ein unnötiger Wasserverbrauch?

## 6. Fazit

Nach dem beobachteten Regen wurden automatische Steuerbefehle zur Bewässerung protokolliert. Die Wasserabgabe an den Düsen wurde um 18:03 Uhr beobachtet. Am folgenden Morgen waren einige der geprüften Töpfe noch auffällig nass. Ob die Bewässerung tatsächlich unnötig war oder eine Überbewässerung beziehungsweise einen Pflanzenschaden verursachte, lässt sich anhand der vorliegenden Informationen nicht abschliessend beurteilen.
