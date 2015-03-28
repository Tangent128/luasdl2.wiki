SDL.getPrefPath
===============

**Available since [2.0.3-2](Version-2-0-3-2)**

Use this function to get the "pref dir". This is meant to be where the application can write personal files (Preferences and save games, etc.) that are specific to the application. This directory is unique per user and per application.

Function
--------

### SYNOPSIS

    path, err = SDL.getPrefPath(organization, application)

### ARGUMENTS

-   organization, the organization name
-   application, the application name

### RETURNS

-   path, the directory or nil on failure
-   err, the error message

