Event handling
==============

Objects
-------

| Object                     | Description       |
|----------------------------|-------------------|
| [Filter](Sdl-FilterObject) | The filter object |

Types
-----

| Type                    | Description     |
|-------------------------|-----------------|
| [Event](Sdl-EventTable) | The event table |

Tables
------

| Table                              | Description                     |
|------------------------------------|---------------------------------|
| [SDL.event](Sdl-EventType)         | The type of event               |
| [SDL.eventAction](Sdl-EventAction) | Action to execute for filtering |
| [SDL.eventWindow](Sdl-EventWindow) | Window event                    |

Functions
---------

| Function                                 | Description                                       |
|------------------------------------------|---------------------------------------------------|
| [SDL.addEventWatch](Sdl-addEventWatch)   | Add a function to watch new events                |
| [SDL.eventState](Sdl-eventState)         | Enable or disable events by types                 |
| [SDL.filterEvents](Sdl-filterEvents)     | Filter events from the queue                      |
| [SDL.flushEvent](Sdl-flushEvent)         | Flush events by type                              |
| [SDL.flushEvents](Sdl-flushEvents)       | Flush events by range                             |
| [SDL.hasEvent](Sdl-hasEvent)             | Check for events by type                          |
| [SDL.hasEvents](Sdl-hasEvents)           | Check for events by range                         |
| [SDL.peepEvents](Sdl-peepEvents)         | Check and optionally get events from the queue    |
| [SDL.pollEvent](Sdl-pollEvent)           | Read pending events                               |
| [SDL.pumpEvents](Sdl-pumpEvents)         | Add all input events to the queue                 |
| [SDL.quitRequested](Sdl-quitRequested)   | Check if the quit event is queued                 |
| [SDL.registerEvents](Sdl-registerEvents) | Register new events                               |
| [SDL.setEventFilter](Sdl-setEventFilter) | Filter events before they are pushed to the queue |
| [SDL.waitEvent](Sdl-waitEvent)           | Wait for event with optional timeout              |


