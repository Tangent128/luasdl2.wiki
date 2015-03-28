UdpSocket:send
==============

Send some data using a channel.

Method
------

### SYNOPSIS

    n, err = function UdpSocket:send(data, channel)

### ARGUMENTS

-   data, the data to send
-   channel, the channel number

### RETURNS

-   n, the number of destinations sent or nil on failure
-   err, the error message

UdpSocket:send
==============

Send some data using an address.

Method
------

### SYNOPSIS

    n, err = function UdpSocket:send(data, address)

### ARGUMENTS

-   data, the data to send
-   address, the address (see [IpAddress](Net-IpAddress))

### RETURNS

-   n, the number of destinations sent or nil on failure
-   err, the error message

