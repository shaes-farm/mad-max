# 1986 Jeep Comanche (MJ) -- Renix 2.5L

## Engine Bay Wiring Map

This guide summarizes the major wiring connections in the engine bay for
the Renix 2.5L system. It focuses on component relationships rather than
exact pinouts so it can be used as a practical reference while working
on the truck.

``` mermaid
flowchart TD

BAT["Battery"]
SR["Starter Relay"]
ST["Starter Motor"]
ALT["Alternator"]
FL["Fusible Link Distribution"]
IGN["Ignition Switch"]
ECU["Renix ECU"]
TPS["Throttle Position Sensor"]
MAP["MAP Sensor"]
IAC["Idle Air Control"]
CTS["Coolant Temp Sensor"]
OIL["Oil Pressure Sender"]
DIST["Distributor / Ignition Module"]
FUSE["Cab Fuse Panel"]

BAT --> SR
SR --> ST
ALT --> SR
SR --> FL

FL --> IGN
FL --> ECU
FL --> FUSE

ECU --> TPS
ECU --> MAP
ECU --> IAC
ECU --> CTS
ECU --> OIL
ECU --> DIST
```

## Major Power Paths

  | Source      | Destination     | Notes                |
  |-------------|----------------|----------------------|
  | Battery     | Starter Relay   | Main vehicle power   |
  | Relay       | Starter         | Cranking current     |
  | Alternator  | Relay           | Charge return        |
  | Relay       | Fusible Links   | Vehicle distribution |

## Sensor Connections (Simplified)
| Sensor      | Function                  |
|-------------|---------------------------|
| TPS         | Throttle position input   |
| MAP         | Engine load measurement   |
| IAC         | Idle speed control        |
| CTS         | Engine temperature        |
| Oil Sender  | Oil pressure gauge        |
| Distributor | Ignition timing signal    |

## Notes

The Renix ECU depends heavily on clean grounds and stable voltage.
Improving ground straps and power wiring significantly improves
reliability.
