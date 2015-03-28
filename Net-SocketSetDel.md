Set:del
=======

Remove a socket from the set. The set will not own the socket anymore.

Method
------

### SYNOPSIS

    length, err = function Set:del(s)

### ARGUMENTS

-   s, the socket to add (see [UdpSocket](Net-UdpSocketObject) or [TcpSocket](Net-TcpSocketObject))

### RETURNS

-   length, the length of the socket set or nil on failure
-   err, the error message

