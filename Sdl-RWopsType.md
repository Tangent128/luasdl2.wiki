SDL.rwopsType
=============

The type of RWops.

Enum
----

### SYNOPSIS

    SDL.rwopsType = {
        Unknown,
        WinFile,
        StdFile,
        JNIFile,
        Memory,
        MemoryRO
    }

### VALUES

-   **Unknown**, custom RWops
-   **WinFile**, Windows file handle
-   **StdFile**, C FILE \*
-   **JNIFile**, Android asset
-   **Memory**, memory
-   **MemoryRO**, memory read only

