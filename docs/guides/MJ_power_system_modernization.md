# Jeep MJ Electrical System Modernization Guide

This guide describes a reliable modern layout for the Jeep MJ
high-current electrical system.

## Recommended Layout

``` mermaid
flowchart TD
    B["Battery"]
    FUSE["100A MAXI Fuse"]
    RELAY["Starter Relay"]
    START["Starter Motor"]
    ALT["Alternator"]
    DIST["Fuse Panel / Vehicle Loads"]
    ENG["Engine Block"]
    FIRE["Firewall Ground"]

    B --> FUSE
    FUSE --> RELAY
    RELAY --> START
    ALT --> FUSE
    RELAY --> DIST

    B --> ENG
    ENG --> FIRE
```
