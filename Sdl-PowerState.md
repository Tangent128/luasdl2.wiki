SDL.powerState
==============

Represents the current power state.

Enum
----

### SYNOPSIS

    SDL.powerState = {
        Unknown,  
        OnBattery,
        NoBattery,
        Charging,
        Charged
    }

### VALUES

-   **Unknown**, cannot determine power status
-   **OnBattery**, not plugged in, running on the battery
-   **NoBattery**, plugged in, no battery available
-   **Charging**, plugged in, charging battery
-   **Charged**, plugged in, battery charged

