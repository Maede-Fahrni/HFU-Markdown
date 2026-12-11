# Drucken mit Badge

## Aufgabe

Luca schickt ein Dokument an den Bürodrucker. Der Druck
startet, sobald er seinen Badge ans Gerät hält. Bis dahin kann er
den Auftrag löschen. Gibt er ihn bis am Abend nicht frei, löscht ihn
das System automatisch.
Was kann nach dem Absenden aus Lucas Druckauftrag werden?
Was löst die jeweilige Änderung aus?

Hier wird das Flussdiagramm gezeichnet

```mermaid
flowchart TD
    A([Start]) --> B[Dokument drucken]
    B --> C{Löschen?}
    C -->|Ja| G([Ende])
    C -->|Nein| D{Badge?}
    D -->|Ja| E[Auftrag freigeben]
    D -->|Nein| F[Keine Druckfreigabe]
    F --> H[Löschung am Abend]
    H --> G
    E --> G
```