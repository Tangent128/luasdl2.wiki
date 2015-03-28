net.resolveHost
===============

Resolve an hostname.

Function
--------

### SYNOPSIS

    address, err = function net.resolveHost(host, port)

### ARGUMENTS

-   host, the hostname or nil for all interfaces (server use)
-   port, the port number

### RETURNS

-   address, the address or nil on failure (see [IpAddress](Net-IpAddress))
-   err, the error message

