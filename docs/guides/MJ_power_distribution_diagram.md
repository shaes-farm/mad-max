# 1986 Jeep Comanche (MJ) 2.5L Renix

## Power Distribution Diagram (High-Current Wiring)

This document shows the simplified high-current wiring layout for the
Jeep MJ power system. It focuses only on 0--8 AWG circuits.

``` mermaid
flowchart TD
    BATT_POS["Battery (+)"]
    BATT_NEG["Battery (-)"]
    RELAY["Starter Relay (Fender Mounted)"]
    STARTER["Starter Motor"]
    ALT["Alternator B+"]
    DIST["Vehicle Power Distribution (Fusible Links)"]
    BLOCK["Engine Block"]
    CHASSIS["Chassis Ground"]
    BODY["Body Ground"]

    BATT_POS -->|2 AWG| RELAY
    RELAY -->|2 AWG| STARTER
    ALT -->|8 AWG| RELAY
    RELAY -->|8 AWG| DIST

    BATT_NEG -->|2 AWG| BLOCK
    BLOCK -->|6 AWG| CHASSIS
    BATT_NEG -->|8 AWG| BODY
```
