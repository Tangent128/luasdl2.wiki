TcpSocket:recv
==============

Receive some data.

Method
------

### SYNOPSIS

    str, length, err = function TcpSocket:recv(count)

### ARGUMENTS

-   count, how much to receive

### RETURNS

-   str, the data received or nil on failure
-   length, the data length or nil on failure
-   err, the error message

