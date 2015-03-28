UdpSocket:bind
==============

Bind the socket to an address.

Method
------

### SYNOPSIS

    channel, err = function UdpSocket:bind(channel, address)

### ARGUMENTS

-   channel, the channel number
-   address, the IP address (see [IpAddress](Net-IpAddress))

### RETURNS

-   channel, the channel number bound or nil on failure
-   err, the error message

