# Drucken mit Badge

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