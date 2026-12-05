# Systembeschreibung Bewässerung – Gartencenter, Aussenbereich 1 (A1)

**Grundlage:** Fallstudie Gartencenter · Ausgangslage
**Dokumentstand der Quelle:** 12. Oktober 2026

---

## 1. Zweck und Abgrenzung

### Zweck
Die Bewässerungsanlage soll die rund **180 Topfpflanzen** im Aussenbereich (A1) bis zum Verkauf mit Wasser versorgen. Es handelt sich vor allem um Stauden und junge Sträucher, die tagsüber zum Verkauf präsentiert werden. Die Töpfe stehen im Freien und sind Sonne, Wind und Regen ausgesetzt; einzelne Standorte trocknen schneller ab als andere.

Dabei gelten zwei Ziele, die gegeneinander abzuwägen sind:

- **Versorgung sicherstellen:** Die Pflanzen sollen bis zum Verkauf ausreichend Wasser erhalten.
- **Unnötige Bewässerung vermeiden:** Die Leitung möchte keinen unnötigen Wasserverbrauch und keine Töpfe, die über längere Zeit nass bleiben.

### Abgrenzung
- **Im Systemumfang:** ausschliesslich die Bewässerung des Aussenbereichs (A1) – vom Wasseranschluss (W1) über das Ventil (V1) bis zur Düsengruppe (D1), einschliesslich Controller (C1), Handtaste, Geräteprotokoll und Betriebsjournal.
- **Ausserhalb des Systemumfangs:** alle anderen Verkaufsflächen des Gartencenters. Diese werden getrennt betreut.

---

## 2. Bestandteile und Beteiligte

### Technische Bestandteile

| Kürzel | Bestandteil | Aufgabe |
|---|---|---|
| **A1** | Aussenbereich 1 | Verkaufsfläche im Freien mit ca. 180 Topfpflanzen (Stauden, junge Sträucher) |
| **W1** | Wasseranschluss | Liefert das Wasser für den Aussenbereich (A1) |
| **V1** | Ventil | Elektrisch schaltbar; öffnet bzw. schliesst den Wasserweg auf Befehl von C1 |
| **D1** | Düsengruppe | Mehrere bodennah angeordnete Mikrosprühdüsen; sprühen auf das Substrat in Wurzelnähe, ohne die Blätter gezielt zu benetzen |
| **C1** | Controller / Steuergerät | Enthält das feste Zeitprogramm, die Handtaste und das Geräteprotokoll; sendet Öffnungs- und Schliessbefehle an V1 |
| – | Handtaste (an C1) | Ermöglicht das manuelle Starten und Beenden eines Laufs |
| – | Geräteprotokoll (in C1) | Automatische Aufzeichnung aller an V1 gesendeten Befehle |
| – | Betriebsjournal | Papiergebundenes, handschriftlich geführtes Journal für Anlässe manueller Läufe und Pflanzenbeobachtungen |

### Beteiligte

| Beteiligte | Rolle im System |
|---|---|
| **Leitung des Gartencenters** | Möchte unnötigen Wasserverbrauch und dauerhaft nasse Töpfe vermeiden |
| **Verkaufsteam** | Achtet darauf, dass die Pflanzen bis zum Verkauf versorgt bleiben; ist am frühen Morgen und gegen Abend regelmässig vor Ort, kann A1 tagsüber aber nicht durchgehend beobachten; kann den Wasseraustritt nur durch Beobachtung vor Ort bestätigen |
| **Verantwortliche Person** | Darf über die Handtaste manuell einen Lauf beginnen und beenden; soll Anlass und Beobachtung im Betriebsjournal festhalten |

---

## 3. Wasserweg und Steuerung

### Wasserweg
Der Wasserweg ist für alle beschriebenen Läufe – automatisch wie manuell – derselbe:

```
W1 Wasseranschluss  ──►  V1 Ventil (elektrisch schaltbar)  ──►  D1 Düsengruppe (Mikrosprühdüsen, bodennah)
                                   ▲
                                   ┊  Befehl: öffnen / schliessen
                                   ┊
                           C1 Controller / Steuergerät
```

```mermaid
flowchart LR
    W1[W1 Wasseranschluss] -->|Wasser| V1[V1 Ventil]
    V1 -->|Wasser| D1[D1 Düsengruppe<br/>Mikrosprühdüsen]
    C1[C1 Controller] -.->|Befehl öffnen / schliessen| V1
    C1 -.->|Eintrag je Befehl| P[(Geräteprotokoll)]
    H[Handtaste] -.-> C1
```

### Steuerung
- Controller (C1) sendet ausschliesslich **Befehle zum Öffnen oder Schliessen** an Ventil (V1).
- Aus einem solchen Befehl allein geht **nicht** hervor, ob an jeder Düse der Düsengruppe (D1) tatsächlich Wasser ausgetreten ist.
- Der tatsächliche Austritt lässt sich nur durch eine **Beobachtung vor Ort** durch das Team bestätigen.

---

## 4. Ausgangszustand vom 12. Oktober 2026

Zum Dokumentstand arbeitet die Anlage mit einem **festen Zeitprogramm**:

| Merkmal | Ausprägung |
|---|---|
| Starttermine | täglich um **06:00 Uhr** und um **18:00 Uhr** |
| Laufdauer | jeweils **10 Minuten** |
| Ablauf je Lauf | Öffnungsbefehl an V1 zu Beginn, Schliessbefehl an V1 zehn Minuten später |
| Läufe pro Tag (automatisch) | 2, insgesamt 20 Minuten geplante Öffnungszeit |
| Eingangsgrössen | keine – C1 verarbeitet weder Wetterdaten noch Messwerte zu Bodenfeuchte oder Lufttemperatur |

Folge: Die Uhrzeiten bleiben gleich – unabhängig davon, ob es gerade geregnet hat oder ob die Töpfe zwischen den beiden Terminen trocken werden.

---

## 5. Handbetrieb

- Eine **verantwortliche Person** kann über die **Handtaste** am Steuergerät zusätzlich einen Lauf **beginnen und beenden**.
- Ein manueller Lauf nutzt denselben Wasserweg (W1 → V1 → D1).
- Ein manueller Lauf **verändert die nächsten geplanten Termine nicht**; das Zeitprogramm (06:00 / 18:00 Uhr) läuft unverändert weiter.
- Wer die Handtaste betätigt, **soll Anlass und Beobachtung im papiergebundenen Betriebsjournal festhalten**.
- Die an V1 gesendeten Befehle eines manuellen Laufs werden im Geräteprotokoll mit der Betriebsart *manuell* gespeichert.

---

## 6. Protokollierung und Beobachtungen

Es gibt zwei getrennte Aufzeichnungen, die sich in Herkunft und Inhalt unterscheiden:

| | **Geräteprotokoll (C1)** | **Betriebsjournal** |
|---|---|---|
| Form | elektronisch, automatisch | papiergebunden, handschriftlich |
| Auslöser | jeder an V1 gesendete Befehl | manueller Lauf sowie Pflanzenbeobachtungen des Teams |
| Inhalt | Datum, Uhrzeit, Betriebsart (*automatisch* / *manuell*) | Anlass und Beobachtung, z. B. nasse Topfoberflächen, trockene Erde, hängende Blätter |
| Enthält **nicht** | gemessene Wassermenge; Rückmeldung über den tatsächlichen Austritt an den Düsen von D1 | – (keine Gerätedaten) |
| Aussagekraft | belegt, dass ein Befehl gesendet wurde – nicht, dass Wasser geflossen ist | beruht auf einzelnen geprüften Töpfen; ohne weitere Untersuchung keine sichere Aussage über alle Pflanzen in A1 |

Pflanzenbeobachtungen stehen ausschliesslich im Betriebsjournal, nicht im Geräteprotokoll.

---

## 7. Daten und Grenzen

### Verfügbare Daten
- Zeitpunkte und Betriebsart aller Öffnungs- und Schliessbefehle an V1 (Geräteprotokoll)
- Handschriftliche Beobachtungen zu einzelnen Töpfen sowie Anlässe manueller Läufe (Betriebsjournal)

### Nicht verfügbare Daten
- Gemessene Wassermenge
- Rückmeldung, ob an den Düsen von D1 tatsächlich Wasser ausgetreten ist
- Wetterdaten (z. B. Regen)
- Messwerte der Bodenfeuchte
- Messwerte der Lufttemperatur

### Grenzen des Systems
- **Kein Bedarfsbezug:** Das Zeitprogramm ist starr; Regen oder schnelles Abtrocknen einzelner Standorte beeinflussen die Bewässerung nicht.
- **Keine Pflanzenerkennung:** C1 kann den Bedarf einzelner Pflanzen nicht erkennen.
- **Keine Ursachenanalyse:** C1 kann keine Ursache für sichtbare Veränderungen an den Pflanzen feststellen.
- **Befehl ≠ Wirkung:** Ein protokollierter Befehl belegt nicht, dass Wasser an jeder Düse ausgetreten ist.
- **Lückenhafte Beobachtung:** Das Verkaufsteam ist nur morgens früh und gegen Abend regelmässig vor Ort; tagsüber wird A1 nicht durchgehend beobachtet.
- **Begrenzte Aussagekraft der Notizen:** Journaleinträge beziehen sich auf einzelne geprüfte Töpfe und lassen ohne weitere Untersuchung keinen sicheren Schluss auf alle rund 180 Pflanzen zu.
- **Getrennte Aufzeichnungen:** Gerätedaten und Beobachtungen liegen in zwei verschiedenen Quellen (elektronisch / Papier) und müssen bei einer Auswertung manuell zusammengeführt werden.
