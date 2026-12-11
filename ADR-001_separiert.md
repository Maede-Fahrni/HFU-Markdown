# ADR-001 – Wetterabhängige Bewässerung im Aussenbereich 1

| Merkmal | Angabe |
|---|---|
| Status | Angenommen gemäss Entscheidungsrahmen 01 |
| Entscheiddatum / Gültigkeit ab | 21. Oktober 2026 |
| Geltungsbereich | Aussenbereich 1 (A1) |
| Entscheidungsverantwortung | Leitung des Aussenbereichs 1 |

## 1. Kontext

Im Aussenbereich (A1) werden rund 180 Topfpflanzen bewässert. Controller (C1) steuert Ventil (V1) bisher täglich um 06:00 und 18:00 Uhr für jeweils zehn Minuten an. Der Wasserweg führt vom Wasseranschluss (W1) über V1 zur Düsengruppe (D1). Die Handtaste ermöglicht manuelle Läufe.

Am 20. Oktober 2026 wurde folgender Vorfall dokumentiert:

| Zeitpunkt | Beobachtung bzw. Protokolleintrag |
|---|---|
| ca. 17:25–17:45 | Regen gemäss Notiz einer Mitarbeiterin; Regenmenge nicht gemessen |
| 17:55 | Stehendes Wasser auf mehreren Topfoberflächen; privater Wetterbildschirm kündigt weiteren Schauer an |
| 18:00 | C1 protokolliert automatischen Öffnungsbefehl an V1 |
| 18:03 | Mitarbeiterin beobachtet Wasseraustritt an D1 |
| 18:10 | C1 protokolliert automatischen Schliessbefehl an V1 |
| Folgender Morgen | Einige geprüfte Töpfe sind noch auffällig nass |

Der Vorfall begründet den Verdacht einer unnötigen Bewässerung, belegt aber weder eine konkrete Wasserverschwendung noch einen Pflanzenschaden. Ob der angekündigte Schauer eintrat, ist unbekannt.

Gemäss Entscheidungsrahmen vom 21. Oktober 2026 kann Wetterdienst (M1) an C1 angebunden werden. M1 liefert zwei voneinander getrennte Angaben für die Umgebung von A1: beobachteter Regen in der vergangenen Stunde und vorhergesagter Schauer in der kommenden Stunde. Beide Angaben können unabhängig voneinander fehlen oder ungültig sein.

Ziel ist es, unnötige Bewässerung und länger anhaltende Nässe zu vermeiden, ohne die ausreichende Wasserversorgung der Pflanzen zu gefährden. Die festen Planungstermine, der Wasserweg und die Handtaste bleiben erhalten. Zusätzliche unabhängige automatische Läufe sind ausgeschlossen.

## 2. Möglichkeiten

| Möglichkeit | Beschreibung | Vorteile | Nachteile |
|---|---|---|---|
| A – Starres Zeitprogramm | Beide Läufe unverändert ausführen | Einfach; unabhängig von Wetterdaten | Bewässerung auch nach Regen |
| B – Nur beobachteten Regen berücksichtigen | Bei gültiger positiver Regenbeobachtung Lauf auslassen; sonst ausführen | Berücksichtigt beobachteten statt nur erwarteten Regen | Bevorstehende Schauer bleiben unberücksichtigt |
| C – Beobachtung und Prognose gleich behandeln | Bei beobachtetem Regen oder angekündigtem Schauer Lauf auslassen; sonst ausführen | Einfache Wetterregel | Fehlprognosen können unnötige Ausfälle verursachen |
| D – Beobachtung und Prognose unterscheiden | Bei beobachtetem Regen auslassen; bei angekündigtem Schauer einmal verschieben und erneut prüfen | Berücksichtigt unterschiedliche Aussagekraft der Wetterdaten | Zusätzliche Steuerungslogik und Abhängigkeit von M1 |

Bei B und C wäre als Rückfallregel bei fehlendem gültigem positivem Regensignal der reguläre Lauf vorgesehen. Bei D wird die Behandlung fehlender Angaben nachfolgend ausdrücklich festgelegt.

## 3. Entscheid

**Möglichkeit D wird gewählt.** C1 wird um eine Schnittstelle zu M1 und eine Wetterregel ergänzt. Die folgende konkrete Regelausgestaltung ist der Architekturvorschlag dieses ADR; die Quellen geben keine fertige Entscheidungstabelle oder Verschiebedauer vor.

### 3.1 Entscheidungsregel an den festen Terminen

C1 prüft um 06:00 und 18:00 Uhr beide Wetterangaben. Fehlende oder ungültige Angaben werden als «unbekannt» behandelt, nicht als «Nein».

| Regen in vergangener Stunde | Schauer in kommender Stunde | Aktion |
|---|---|---|
| Ja | Ja | Auslassen |
| Ja | Nein | Auslassen |
| Ja | Unbekannt | Auslassen |
| Nein | Ja | Einmal um 60 Minuten verschieben |
| Nein | Nein | Ausführen |
| Nein | Unbekannt | Ausführen |
| Unbekannt | Ja | Einmal um 60 Minuten verschieben |
| Unbekannt | Nein | Ausführen |
| Unbekannt | Unbekannt | Ausführen |

Ein ausgeführter automatischer Lauf dauert weiterhin zehn Minuten. Bei vollständigem Ausfall von M1 gilt somit das bisherige Zeitprogramm als Rückfallregel.

### 3.2 Einmalige Verschiebung

Ein verschobener Morgenlauf wird um 07:00 Uhr, ein verschobener Abendlauf um 19:00 Uhr erneut beurteilt. Die Verschiebung um 60 Minuten orientiert sich am Prognosezeitraum von M1.

- C1 ruft beide Wetterangaben erneut ab.
- Wird für die vergangene Stunde gültig Regen gemeldet, entfällt der Lauf.
- Andernfalls wird der Lauf für zehn Minuten ausgeführt, auch wenn erneut ein Schauer angekündigt wird oder Angaben fehlen.
- Eine weitere Verschiebung oder ein späterer automatischer Nachhollauf findet nicht statt.
- Der verschobene Lauf ersetzt den ursprünglichen Lauf; er ist kein zusätzlicher unabhängiger automatischer Lauf. Die nächsten festen Termine bleiben unverändert.

### 3.3 Handbetrieb

Eine verantwortliche Person kann unabhängig von der Wetterregel bei beobachtetem Bewässerungsbedarf über die Handtaste einen manuellen Lauf starten und beenden. Bei erkennbar unnötiger Bewässerung soll sie einen laufenden automatischen Lauf ebenfalls über die Handtaste beenden können; diese Priorisierung ist als neue Anforderung an C1 umzusetzen.

Der Handbetrieb hat Vorrang. Ein zum selben Zeitpunkt anstehender automatischer Lauf wird bei aktivem Handbetrieb nicht zusätzlich gestartet. Ein manueller Start während einer offenen Verschiebung hebt den verschobenen Lauf auf, damit keine unmittelbare automatische Doppelbewässerung erfolgt. Die nächsten regulären Termine bleiben unverändert. Anlass und Beobachtung werden im Betriebsjournal festgehalten.

### 3.4 Architektur und Protokollierung

#### 3.4.1 Wasserweg

```mermaid
flowchart TD
    W1[W1 – Wasseranschluss] -->|Wasser| V1[V1 – Ventil]
    V1 -->|Wasser| D1[D1 – Düsengruppe]
    D1 -->|Bewässerung| A1[A1 – ca. 180 Topfpflanzen]
    classDef water fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class W1,V1,D1,A1 water
    linkStyle default stroke:#2563eb,stroke-width:3px
```

Der physische Wasserweg bleibt unverändert.

#### 3.4.2 Steuerbefehle

```mermaid
flowchart TD
    Z[Zeitprogramm 06:00 und 18:00] --> C1[C1 – Controller mit Wetterregel]
    H[Handtaste] -->|Start / Stopp| C1
    C1 -->|Öffnungsbefehl| V1[V1 – Ventil]
    C1 -->|Schliessbefehl| V1
    C1 -->|Protokollierung| G[Geräteprotokoll]
    classDef control fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    class Z,H,C1,V1,G control
    linkStyle default stroke:#ea580c,stroke-width:2px
```

Der Handbetrieb hat Vorrang. Ein ausgeführter automatischer Lauf dauert zehn Minuten.

#### 3.4.3 Wetterinformationen

```mermaid
flowchart TD
    M1[M1 – Wetterdienst] --> R[Regen in vergangenen 60 Minuten]
    M1 --> P[Schauerprognose für kommende 60 Minuten]
    R --> C1[C1 – Controller mit Wetterregel]
    P --> C1
    C1 -->|Gültige positive Regenbeobachtung| A[Lauf auslassen]
    C1 -->|Sonst gültige positive Schauerprognose| B[Lauf einmal um 60 Minuten verschieben]
    C1 -->|Sonst| C[Lauf ausführen]
    B --> E[Erneuter Wetterabruf um 07:00 oder 19:00]
    E -->|Gültige positive Regenbeobachtung| A
    E -->|Kein gültiges positives Regensignal| C
    classDef weather fill:#dcfce7,stroke:#16a34a,color:#14532d
    class M1,R,P,C1,A,B,C,E weather
    linkStyle default stroke:#16a34a,stroke-width:2px
```

Beide Wetterangaben werden unabhängig auf Gültigkeit geprüft. Bei vollständigem Ausfall von M1 gilt das bisherige Zeitprogramm. Die Handbetriebspriorität gemäss Abschnitt 3.3 bleibt vorbehalten.

#### 3.4.4 Gesamtdiagramm

```mermaid
flowchart TD
    M1[Wetterdienst M1] -. Regenbeobachtung und Prognose .-> C1[Controller C1 mit Wetterregel]
    Z[Zeitprogramm 06:00 und 18:00] -. Planungstermine .-> C1
    H[Handtaste] -. Start / Stopp .-> C1
    C1 -. Öffnen / Schliessen .-> V1[Ventil V1]
    W1[Wasseranschluss W1] --> V1
    V1 --> D1[Düsengruppe D1]
    D1 --> A1[Topfpflanzen A1]
    C1 --> G[Geräteprotokoll]
    classDef water fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef control fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef weather fill:#dcfce7,stroke:#16a34a,color:#14532d
    class W1,V1,D1,A1 water
    class Z,H,C1 control
    class M1 weather
    linkStyle 0 stroke:#16a34a,stroke-width:2px,stroke-dasharray:3 3
    linkStyle 1,2,3 stroke:#ea580c,stroke-width:2px,stroke-dasharray:6 3
    linkStyle 4,5,6 stroke:#2563eb,stroke-width:3px
    linkStyle 7 stroke:#888888,stroke-width:2px
```

**Legende:** Blau = Wasserweg; Orange = Steuerbefehle und Steuersignale; Grün = Wetterinformationen; Grau = Protokollierung.

Die Farben dienen der visuellen Unterscheidung. Die Diagramme zeigen die Soll-Architektur, nicht eine nachgewiesene technische Umsetzung.

Das Geräteprotokoll wird als neue Anforderung um den geplanten Termin, Prüfzeitpunkt, beide Wetterangaben einschliesslich Gültigkeit, Regelentscheid, Entscheidungsgrund und gegebenenfalls Verschiebezeitpunkt oder manuelle Aufhebung ergänzt. Auch ausgelassene Läufe werden protokolliert. Die bisherigen Einträge zu Ventilbefehlen bleiben erhalten.

## 4. Begründung

Beobachteter Regen ist ein stärkerer Hinweis auf bereits erfolgte Niederschläge als eine Prognose. Deshalb führt eine gültige positive Regenbeobachtung zum Auslassen des geplanten Laufs. Sie ist dennoch kein Nachweis ausreichender Topffeuchtigkeit.

Eine Schauerprognose allein führt nicht zum endgültigen Ausfall, sondern zu einer einmaligen Verschiebung. Dadurch kann nach Ablauf des Prognosezeitraums geprüft werden, ob M1 tatsächlich Regen meldet. Die Begrenzung verhindert eine endlose Verschiebung bei wiederholten Prognosen.

Bei fehlenden Daten ohne gültigen positiven Wetterhinweis wird bewässert, um einen unbegrenzten Ausfall der Pflanzenversorgung aufgrund einer Störung von M1 zu vermeiden. Dies nimmt das Risiko einer unnötigen Bewässerung bewusst in Kauf. Der Handbetrieb erlaubt eine Korrektur aufgrund lokaler Beobachtungen.

Auf den Regenvorfall angewendet hätte die Regel den Lauf um 18:00 Uhr ausgelassen, **sofern M1 zu diesem Zeitpunkt gültig Regen in der vergangenen Stunde gemeldet hätte**. Bei ausschliesslich gültiger Schauerprognose wäre der Lauf auf 19:00 Uhr verschoben worden. Historische M1-Daten liegen nicht vor; der tatsächliche alternative Verlauf lässt sich deshalb nicht nachweisen.

## 5. Folgen und Grenzen

### 5.1 Erwartete Folgen

- Die Steuerung kann auf beobachteten und vorhergesagten Regen unterschiedlich reagieren.
- Pro geplantem Termin erfolgt höchstens ein automatischer Lauf; die automatische Gesamtlaufzeit beträgt weiterhin höchstens 20 Minuten pro Tag.
- Unnötige Bewässerung kann reduziert werden. Eine konkrete Wassereinsparung oder Schutzwirkung ist nicht nachgewiesen.
- C1 benötigt eine M1-Anbindung, Datenvalidierung, Zustandsverwaltung für verschobene Läufe und erweiterte Protokollierung.
- Das Verkaufsteam muss weiterhin Pflanzen beobachten und bei Bedarf manuell eingreifen.

### 5.2 Risiken und Grenzen

- Wetterinformationen für die Umgebung von A1 können von den tatsächlichen Bedingungen einzelner Töpfe abweichen.
- Auch geringer Regen kann zum Auslassen eines Laufs führen, da keine Regenmenge berücksichtigt wird. Einzelne Pflanzen können dadurch zu wenig Wasser erhalten.
- Fehlende Wetterdaten können trotz Regen zur Bewässerung führen; eine falsche Prognose kann einen Lauf unnötig verzögern.
- Es werden keine Bodenfeuchte- oder Temperatursensoren eingeführt. Der Wasserbedarf einzelner Pflanzen bleibt unbekannt.
- Ventilbefehle belegen weder die tatsächliche Wasserabgabe noch die abgegebene Wassermenge.
- Eine durchgehende personelle Überwachung ist nicht gewährleistet. Andere Verkaufsflächen und zusätzliche unabhängige automatische Läufe liegen ausserhalb des Entscheids.
- Schnittstellenformat, Abrufzeitlimit und technische Gültigkeitskriterien von M1 sowie die konkrete Umsetzung in C1 sind noch zu spezifizieren.
- Gemäss Entscheidungsrahmen übernimmt die Leitung die dokumentierte Regel ab dem 21. Oktober 2026. Eine technische Umsetzung oder gemessene Wirkung ist durch die Unterlagen nicht belegt.

### 5.3 Vorgeschlagene Überprüfung

Vor Inbetriebnahme sind alle neun Kombinationen der Entscheidungstabelle, die erneute Prüfung nach Verschiebung, der Ausfall von M1, die Handbetriebspriorität und die Protokollierung zu testen. Im Betrieb sollen Geräteprotokoll und Betriebsjournal gemeinsam ausgewertet werden. Ohne zusätzliche Messungen sind daraus keine quantitativen Aussagen über Wassereinsparungen oder vermiedene Pflanzenschäden ableitbar.

## Quellen

1. [04_Vorgaben_fuer_die_Wetterregel.pdf](04_Vorgaben_fuer_die_Wetterregel.pdf), S. 1, Entscheidungsrahmen 01, 21. Oktober 2026, einschliesslich Systemgrafik.
2. [systembeschreibung_chatGPT.md](systembeschreibung_chatGPT.md), Abschnitte 1–7, Ausgangslage vom 12. Oktober 2026.
3. [03_Regenvorfall-1.pdf](03_Regenvorfall-1.pdf), S. 1, Vorfallnotiz 01 vom 20. Oktober 2026, einschliesslich Protokollauszug und Vorfallgrafik.
