SDL net
=======

Additional module for [SDL\_net](https://www.libsdl.org/projects/SDL_net/).

Module
------

    local net = require "SDL.net" 

Types
-----

| Type                       | Description                       |
|----------------------------|-----------------------------------|
| [IpAddress](Net-IpAddress) | An internet IP address definition |

Objects
-------

| Object                           | Description      |
|----------------------------------|------------------|
| [Set](Net-SetObject)             | A set of sockets |
| [UdpSocket](Net-UdpSocketObject) | A UDP socket     |
| [TcpSocket](Net-TcpSocketObject) | A TCP socket     |

Functions
---------

| Function                           | Description           |
|------------------------------------|-----------------------|
| [net.init](Net-init)               | Initialize the module |
| [net.resolveHost](Net-resolveHost) | Resolve a hostname    |
| [net.resolveIp](Net-resolveIp)     | Resolve an ip address |
| [net.set](Net-set)                 | Create a new set      |
| [net.openTcp](Net-openTcp)         | Create a TCP socket   |
| [net.openUdp](Net-openUdp)         | Create a UDP socket   |
| [net.quit](Net-quit)               | Close the module      |


