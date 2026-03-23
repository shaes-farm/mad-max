# 1986 Jeep Comanche (MJ)

## Combined Vacuum and Electrical Engine Bay Layout

This diagram combines the major electrical power system and vacuum
routing to help plan hose and wiring placement while rebuilding the
engine bay.

``` mermaid
flowchart TD

BAT["Battery"]
SR["Starter Relay"]
ALT["Alternator"]
ST["Starter Motor"]
DIST["Power Distribution (Fusible Links)"]
ECU["Renix ECU"]

MAN["Intake Manifold Vacuum"]
MAP["MAP Sensor"]
BOOST["Brake Booster"]
CCV["Crankcase Vent"]
HVAC["HVAC Vacuum Reservoir"]

BAT --> SR
SR --> ST
ALT --> SR
SR --> DIST
DIST --> ECU

MAN --> MAP
MAN --> BOOST
MAN --> CCV
MAN --> HVAC
```

## Electrical Routing Guidelines

-   Keep heavy-gauge wires along the **inner fender path** where factory
    looms run.
-   Separate high-current cables from ECU signal wiring when possible.
-   Use loom and clamps near exhaust components.

## Vacuum Routing Guidelines

  | Component      | Vacuum Source                        |
  | -------------- | ------------------------------------ |
  | MAP Sensor     | Direct manifold vacuum               |
  | Brake Booster  | Manifold vacuum via check valve      |
  | CCV System     | Rear valve cover to manifold         |
  | HVAC Controls  | Manifold via reservoir/check valve   |

## Clean Engine Bay Strategy

1.  Route heavy electrical cables first.
2.  Install vacuum lines second.
3.  Secure both with factory-style loom and clamps.
4.  Avoid crossing vacuum lines over hot exhaust components.

This approach results in a much cleaner and more serviceable engine bay.
