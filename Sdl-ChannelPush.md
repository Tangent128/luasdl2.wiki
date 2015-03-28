Channel:push
============

Push a value to the queue. This function also signals the arrival of the value to waiting threads.

Method
------

### SYNOPSIS

    ret, err = function Channel:push(value)

### ARGUMENTS

-   value, the value

### RETURNS

-   ret, true on success or nil on failure
-   err, the error message

