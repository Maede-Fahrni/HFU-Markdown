# Systembeschreibung – Bewässerung Gartencenter

**System:** Bewässerung Aussenbereich 1 (A1)  
**Dokumentstand der Ausgangslage:** 12. Oktober 2026

## 1. Zweck und Abgrenzung

Das Bewässerungssystem dient der Versorgung von ungefähr 180 Topfpflanzen im Aussenbereich (A1) des Gartencenters. Es handelt sich hauptsächlich um Stauden und junge Sträucher, die tagsüber zum Verkauf präsentiert werden.

Ziel ist es, die Pflanzen bis zum Verkauf ausreichend mit Wasser zu versorgen und gleichzeitig unnötigen Wasserverbrauch sowie länger anhaltende Nässe in den Töpfen zu vermeiden.

Die Systembeschreibung umfasst ausschliesslich die Bewässerung des Aussenbereichs (A1), einschliesslich Wasserführung, Steuerung, Handbetrieb und Protokollierung. Andere Verkaufsflächen werden getrennt betreut und liegen ausserhalb der Systemgrenze.

## 2. Bestandteile und Beteiligte

### 2.1 Systembestandteile

| Kennung | Bestandteil | Funktion |
|---|---|---|
| A1 | Aussenbereich 1 | Verkaufsfläche mit ungefähr 180 Topfpflanzen |
| W1 | Wasseranschluss | Bereitstellung des Bewässerungswassers |
| V1 | Elektrisch schaltbares Ventil | Öffnen und Schliessen des Wasserwegs |
| D1 | Düsengruppe | Bodennah angeordnete Mikrosprühdüsen zur Bewässerung des Substrats |
| C1 | Controller (Steuergerät) | Zeitgesteuerte und manuell ausgelöste Ventilbefehle sowie Geräteprotokollierung |
| – | Handtaste | Manuelles Starten und Beenden eines Bewässerungslaufs |
| – | Geräteprotokoll | Elektronische Aufzeichnung der gesendeten Ventilbefehle |
| – | Betriebsjournal | Papiergebundene Dokumentation von Anlässen und Beobachtungen |

### 2.2 Beteiligte

| Beteiligte | Aufgaben und Interessen |
|---|---|
| Leitung des Gartencenters | Unnötigen Wasserverbrauch und länger anhaltende Nässe vermeiden |
| Verkaufsteam | Versorgung der Pflanzen sicherstellen und Beobachtungen vor Ort durchführen |
| Verantwortliche Person | Bei Bedarf einen manuellen Lauf starten und beenden sowie Anlass und Beobachtung dokumentieren |

## 3. Wasserweg und Steuerung

### 3.1 Wasserweg

Das Wasser fliesst vom Wasseranschluss (W1) über das elektrisch schaltbare Ventil (V1) zur Düsengruppe (D1). Die Mikrosprühdüsen bewässern das Substrat in der Nähe der Pflanzenwurzeln. Die Blätter werden nicht gezielt benetzt.

Der Wasserweg ist im Automatik- und Handbetrieb identisch.

### 3.2 Steuerung

Controller (C1) sendet Öffnungs- und Schliessbefehle an Ventil (V1). Die Befehle werden durch das feste Zeitprogramm oder durch die Betätigung der Handtaste ausgelöst.

Ein gesendeter Befehl bestätigt nicht, dass tatsächlich an jeder Düse Wasser ausgetreten ist. Der Wasseraustritt kann nur durch eine Beobachtung vor Ort bestätigt werden.

### 3.3 Systemübersicht

```mermaid
flowchart TD
    Z[Festes Zeitprogramm] --> C1[Controller C1]
    H[Handtaste] --> C1
    C1 -. Öffnungs- und Schliessbefehle .-> V1[Ventil V1]
    W1[Wasseranschluss W1] --> V1
    V1 --> D1[Düsengruppe D1]
    D1 --> A1[Substrat der Topfpflanzen in A1]
    C1 --> G[Geräteprotokoll]
    T[Verkaufsteam / verantwortliche Person] --> H
    A1 -. Beobachtung vor Ort .-> T
    T --> B[Betriebsjournal]
```

Die Darstellung orientiert sich an der Systemgrafik auf Seite 1 der Beilage. Der Wasserweg verläuft von W1 über V1 und D1 zu den Pflanzen; die Steuerbefehle verlaufen von C1 zu V1.

## 4. Ausgangszustand vom 12. Oktober 2026

Controller (C1) verfügt über ein festes tägliches Zeitprogramm mit zwei Bewässerungsläufen.

| Lauf | Öffnungsbefehl | Schliessbefehl | Geplante Dauer |
|---|---|---|---|
| Morgen | 06:00 Uhr | 06:10 Uhr | 10 Minuten |
| Abend | 18:00 Uhr | 18:10 Uhr | 10 Minuten |
| **Total pro Tag** | | | **20 Minuten** |

Die Schliesszeiten und die tägliche Gesamtdauer ergeben sich rechnerisch aus dem beschriebenen Zeitprogramm. Sie belegen keine tatsächliche Wasserabgabe.

Die Pflanzen stehen im Freien und sind Sonne, Wind und Regen ausgesetzt. Einzelne Standorte trocknen schneller ab als andere. Die Bewässerungszeiten bleiben unabhängig von diesen Einflüssen unverändert.

Das Verkaufsteam ist am frühen Morgen und gegen Abend regelmässig vor Ort. Eine durchgehende Beobachtung während des Tages ist nicht möglich.

## 5. Handbetrieb

Eine verantwortliche Person kann über die Handtaste am Controller (C1) einen zusätzlichen Bewässerungslauf starten und beenden.

1. Die verantwortliche Person betätigt die Handtaste zum Starten des Laufs.
2. Controller (C1) sendet einen Öffnungsbefehl an Ventil (V1).
3. Die verantwortliche Person beendet den Lauf über die Handtaste.
4. Controller (C1) sendet einen Schliessbefehl an Ventil (V1).
5. Anlass und Beobachtung sollen im papiergebundenen Betriebsjournal festgehalten werden.

Ein manueller Lauf verändert die nächsten geplanten Bewässerungstermine nicht. Eine feste Dauer für manuelle Läufe ist in der Beilage nicht angegeben.

## 6. Protokollierung und Beobachtungen

### 6.1 Geräteprotokoll

Controller (C1) protokolliert jeden an Ventil (V1) gesendeten Befehl mit folgenden Angaben:

- Datum
- Uhrzeit
- Betriebsart (automatisch oder manuell)
- Gesendeter Befehl (Öffnen oder Schliessen)

Das Geräteprotokoll dokumentiert die Steuerbefehle, nicht die tatsächlich abgegebene Wassermenge oder den Wasseraustritt an den einzelnen Düsen.

### 6.2 Betriebsjournal

Pflanzenbeobachtungen werden handschriftlich im Betriebsjournal des Gartencenters erfasst. Bei Handbetrieb sollen zusätzlich Anlass und Beobachtung dokumentiert werden.

Beispiele für Beobachtungen:

- Nasse Topfoberflächen
- Trockene Erde
- Hängende Blätter

Diese Beispiele sind keine nachgewiesenen Ereignisse am 12. Oktober 2026. Die Beobachtungen beziehen sich auf einzelne geprüfte Töpfe und lassen ohne weitere Untersuchung keine sichere Aussage über sämtliche Pflanzen zu.

## 7. Daten und Grenzen

### 7.1 Datenverfügbarkeit

| Daten | Verfügbarkeit |
|---|---|
| Datum und Uhrzeit der Ventilbefehle | Im Geräteprotokoll |
| Betriebsart | Im Geräteprotokoll |
| Öffnungs- und Schliessbefehle | Im Geräteprotokoll |
| Anlass manueller Läufe | Soll im Betriebsjournal dokumentiert werden |
| Pflanzenbeobachtungen | Handschriftlich im Betriebsjournal |
| Gemessene Wassermenge | Nicht im Geräteprotokoll vorhanden |
| Tatsächlicher Wasseraustritt an den Düsen | Keine Rückmeldung im Geräteprotokoll; Beobachtung vor Ort erforderlich |
| Wetterdaten | Werden von C1 nicht verarbeitet |
| Bodenfeuchtemesswerte | Werden von C1 nicht verarbeitet |
| Lufttemperaturmesswerte | Werden von C1 nicht verarbeitet |
| Wasserbedarf einzelner Pflanzen | Kann von C1 nicht erkannt werden |

### 7.2 Systemgrenzen und Aussagegrenzen

- Das System arbeitet zeitgesteuert und passt seine Bewässerungstermine nicht an Regen oder Trockenheit an.
- Die tatsächliche Wasserabgabe kann aus den Steuerbefehlen allein nicht nachgewiesen werden.
- Der Wasserbedarf einzelner Pflanzen kann durch den Controller nicht ermittelt werden.
- Ursachen sichtbarer Pflanzenveränderungen können durch den Controller nicht festgestellt werden.
- Die Beobachtungen einzelner Töpfe sind nicht ohne weitere Untersuchung auf alle Pflanzen übertragbar.
- Eine durchgehende Überwachung durch das Verkaufsteam ist nicht gewährleistet.
- Andere Verkaufsflächen sind nicht Bestandteil des beschriebenen Systems.

### 7.3 Nicht spezifizierte Angaben

Die Beilage enthält keine konkreten Angaben zur Durchflussmenge, zum Wasserdruck, zur genauen Anzahl der Düsen oder zur Dauer einzelner manueller Läufe. Ebenso enthält sie keine konkreten historischen Protokolleinträge. Diese Angaben werden deshalb nicht ergänzt oder geschätzt.

## 8. Quelle

Fallstudie Gartencenter – Ausgangslage: *Systembeschreibung des Gartencenters, Aussenbereich 1*, Dokumentstand 12. Oktober 2026, Seiten 1–2, einschliesslich der Systemgrafik auf Seite 1. Beilage: `02_Ausgangslage_Systembeschreibung(1).pdf`.
