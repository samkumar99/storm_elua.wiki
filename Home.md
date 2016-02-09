# Storm embedded Lua

Automatically available to you in every Lua program on the storm are a bunch of utilities that let you interact with the hardware, and write more concise firmware. This documents them:

## STORM.IO

These functions are used for manipulating gpio pins

#### storm.io.set_mode(direction, pin1, pin2, pin3 ... ) -> nil

    direction := storm.io.{INPUT, OUTPUT}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}, storm.io.GP0}

This sets the direction of a pin. There is no default direction of a pin, so you should not assume that a pin will have a particular direction upon boot (although it is most often input).

#### storm.io.set(value, pin1, pin2, pin3 ... ) -> nil

    value := {0, 1, storm.io.TOGGLE}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}, storm.io.GP0}

For an output pin, set it high(1) or low(0).

#### storm.io.get(pin1, pin2, pin3 ... ) -> val1, val2, val3 ...

    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

Get the schmitt trigger filtered value of a pin. This only works if the pin is an input. It will not return the current drive value of an output pin, use storm.io.getd() for that.

#### storm.io.getd(pin1, pin2, pin3 ... ) -> val1, val2, val3 ...

    pin := {storm.io.D{0..13}, storm.io.A{0..5}, storm.io.GP0}

Get the current drive value of the pin (what would be driven if the pin were an output).

#### storm.io.set_pull(mode, pin1, pin2 ... ) -> nil

    mode := storm.io.PULL_{NONE, UP, DOWN, KEEP}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

Activate internal pullup/pulldown current sources. These are useful for lightly driving a line, often with buttons or keypads.

#### storm.io.watch_single(transition, pin, callback) -> handle

    transition := storm.io.{RISING, FALLING, CHANGE}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}}
    callback := function() -> nil

Bind the given callback to be executed when the transition occurs on the pin. As soon as the callback is invoked, it will be deregistered, so it will only be invoked once. The handle can be used to cancel the callback before it occurs, but should be discarded as soon as the callback has occurred. It is an error to invoke cancel_watch() on a handle when the callback has been invoked.

#### storm.io.watch_all(transition, pin, callback) -> handle

    transition := storm.io.{RISING, FALLING, CHANGE}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}}
    callback := function() -> nil

Bind the given callback to be executed whenever the transition occurs on the pin. Unlike watch_single(), the binding will persist until cancel_watch() is invoked on the returned handle.

#### storm.io.cancel_watch(handle) -> nil

    handle := a return value from storm.io.watch_{single, all}

Cancel the watch binding associated with handle. It is an error to invoke this function more than once on a given handle, or to invoke it on a handle associated with an already invoked callback bound with watch_single()

## STORM.OS

#### storm.os.invokePeriodically(interval, function, arg0, arg1, arg2 ... argN) -> handle

    interval := timer ticks (positive integer)
    function := function(...) -> nil
    argX := any

Every interval ticks, invoke the given function with the given arguments. The arguments are an optimisation as less memory is required to store these arguments than to store a closure that curries the target function. The returned handle can be passed to storm.os.cancel()

#### storm.os.invokeLater(delay, function, arg0, arg1, arg2 ... argN) -> handle

    delay := timer ticks (positive integer)
    function := function(...) -> nil
    argX := any

In delay ticks, invoke the given function with the given arguments. The arguments are an optimisation as less memory is required to store these arguments than to store a closure that curries the target function. The returned handle can be passed to storm.os.cancel(). It is an error to pass the handle for an already invoked function to storm.os.cancel()

#### storm.os.reset() -> noreturn

Performs a full system reset

#### storm.os.cancel(handle) -> nil

    handle := a return value from storm.os.invoke{Later, Periodically}

Cancel a deferred function invocation. It is an error to cancel a handle more than once, or to cancel a handle returned from invokeLater after the invocation has occurred. 

#### storm.os.now(shift) -> number

    shift := storm.os.SHIFT_{0, 16, 48}

The kernel maintains an 80 bit uptime counter. This function allows 32 bit sections of this counter to be obtained. Note that negative values are possible, as storm_elua treats all numbers as signed 32 bit integers, even when the returned slice is unsigned. Please ensure your arithmetic caters for this. To convert the uptime counter value into units of wall time, you can divide it by one of storm.os.{MILLISECOND, SECOND, MINUTE, HOUR}.

#### storm.os.run_callback() -> nil

This function is for internal use and you should not need to use it. This tells the kernel to inject a callback invocation stack frame onto the current stack and branch to it. If no callbacks are waiting to be executed, the function returns execution to the payload.

#### storm.os.wait_callback() -> nil

This function is for internal use and you should not need to use it. This tells the kernel to inject a callback invocation stack frame onto the current stack and branch to it. If no callbacks are waiting to be executed, the processor will enter a sleep mode until a callback is ready for execution.

#### storm.os.kyield() -> nil

The current configuration of the kernel is tickless with cooperative preemption. This means that if a payload is executing a large section of code with no syscalls in it, it can starve the kernel of execution cycles. This function is noop syscall that can be inserted into such code to allow the kernel to execute.

#### storm.os.stormshell(text) -> nil

    text := lua code

This adds text to the stormshell buffer. If the buffer represents a complete lua chunk, it will be compiled and evaluated in the invoking context. Note that the chunk is isolated, locals within the chunk will not be available after the chunk finishes executing.

#### storm.os.read_stdin(callback) -> nil

    callback := function(text) -> nil

Register a callback to be executed as soon as text is available on stdin. Note that stdin is _not_ line buffered. The callback is deregistered as soon as it is invoked. It is an error to have more than one callback registered at a time.

#### storm.os.nodeid() -> uint16

Return the serial number of the node.

#### storm.os.getmac() -> array

Returns the MAC address of the node as a length-6 Lua array of integers.

#### storm.os.getmacstring() -> string

Returns the MAC address of the node as a string formatted as "XX:XX:XX:XX:XX:XX"

#### storm.os.getipaddr() -> array

Returns the global IPv6 address of the node as a length-16 Lua array of integers.

#### storm.os.getipaddrstring() -> string

Returns the global IPv6 address of the node as a string formatted as "XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX"

#### storm.os.addroute(prefix, prefix_len, next_hop, interface) -> error or route index key

Adds an entry to the internal routing table. Packets matching the first `prefix_len` (integer) bytes of the `prefix` (valid IPv6 address as string) will be forwarded to `next_hop` (valid IPv6 address as string) via `interface` (integer). The interface can be one of
* `storm.os.ROUTE_IFACE_ALL`: all interfaces
* `storm.os.ROUTE_IFACE_154`: the 802.15.4 interface (radio)
* `storm.os.ROUTE_IFACE_PPP`: PPP interface -- not needed for most applications
* `storm.os.ROUTE_IFACE_ETH0`: the ethernet interface (used by border router)

Returns an error or a valid positive key for the routing table entry.

#### storm.os.delroute(route_key) -> error

Removes the entry with the given `route_key` (integer) from the routing table.

#### storm.os.getroute(route_key) -> routing table entry

Retrieves the routing table entry corresponding to `route_key` (integer) and returns it as a Lua table with the following keys:

* `route_key`: the routing table key for this entry
* `prefix`: the IPv6 address prefix used to match addresses for forwarding
* `prefixlen`: the length of the prefix used for matching
* `next_hop`: the forwarding address for addresses that match the prefix
* `ifindex`: the interface to be forwarded over

#### storm.os.lookuproute(prefix, prefixlen) -> routing table entry

Looks in the routing table for an entry that matches the given `prefix` at the given length `prefixlen`.
Returns a routing table entry.

#### storm.os.gettable() -> array of routing table entries

Retrieves all entries of the routing table that do not have the `valid` member set to 0. This will return both valid and invalid entries, but not "empty" ones. Returns an array of routing table entries.


## STORM.NET

#### storm.net.udpsocket(port, callback) -> socket

    port := uint16
    callback := function(payload, srcip, srcport) -> nil

Create a new AF_INET6 SOCK_DGRAM socket and bind it to the given port. If any traffic arrives for the given port, the callback will be invoked with the payload, source ip address (in text form) and source port. The returned socket handle can be used for sending traffic or closing the port.

#### storm.net.close(socket) -> nil

    socket := a return value from storm.net.udpsocket()

Close the given socket. No more traffic will be delivered to the sockets callback after closing and it is an error to send traffic using the socket after closing. It is an error to close a socket more than once.

#### storm.net.sendto(socket, payload, address, destport) -> number

    socket := a return value from storm.net.udpsocket()
    payload := a binary string
    address := an ipv6 address in human readable form
    destport := uint16

Send a packet on the given socket, to the given ip address and port. Returns 1 on success, 0 on failure. Success does not imply successful delivery, just that the transmission was attempted. Failure usually indicates that you attempted to send a packet before the kernel had a chance to send the previous packet.

#### storm.net.stats() -> blipstats

Returns a 20 byte packed string that obeys the pm.storm.attr.blipstats SVCD format structure (see [The SVCD Manifest](https://raw.githubusercontent.com/UCB-IoET/svc/master/manifest.json))

#### storm.net.tcpactivesocket()
Creates a new AF_INET6 SOCK_STREAM socket, capable of initiating a TCP connection via "active open".
Returns nil if the socket could not be created.

#### storm.net.tcpaddconnectdone(socket, connectDone)
Given SOCKET (an active socket) and CONNECTDONE (a callback), binds CONNECTDONE to SOCKET.
The connectDone callback is fired when a connection is established.

#### storm.net.tcpaddrecvready(socket, recvReady)
Given SOCKET (an active socket) and RECVREADY (a callback), binds RECVREADY to SOCKET.
The recvReady callback is fired when the socket's receive buffer transitions from empty to not empty, indicating that the application can read more data (i.e., that a call to tcprecv will yield at least one byte of data). It is also fired when a FIN is received on the socket. It is invoked with two arguments, namely the socket itself, and a boolean which is true if a FIN was received.

#### storm.net.tcpaddconnectionlost(socket, connectionLost)
Given SOCKET (an active socket) and CONNECTIONLOST (a callback), binds CONNECTIONLOST to SOCKET.
The connectionLost callback is fired when a connection is terminated and the socket has entered the closed state and is ready for reuse. It is called with one argument, which is 0 if the connection was terminated ceremoniously, or nonzero if it was ended abruptly; its value is the POSIX errno corresponding to the error. The error codes are storm.net.{EBADF, ENOMEM, ENFILE, ECONNABORTED, ECONNRESET, ENOBUFS, EISCONN, ENOTCONN, ESHUTDOWN, ETIMEDOUT, ECONNREFUSED}.

#### storm.net.tcppassivesocket()
Creates a new AF_INET6 SOCK_STREAM socket, capable of listening via "passive open" for a TCP connection.
Returns nil if the socket could not be created.

#### storm.net.tcpaddacceptdone(socket, acceptDone)
Given SOCKET (a passive socket) and ACCEPTDONE (a callback), binds ACCEPTDONE to SOCKET.
The acceptDone callback is fired when a connection is accepted; when this happens, the passive socket stops listening; tcplistenaccept() must be called again for this socket to accept another connections. The callback is invoked with four arguments: (1) the new active socket corresponding to the connection, (2) the IP address of the entity whose connection was accepted, (3) the foreign port number of the accepted connection, and (4) the passive socket used to accept the connection. The active socket may not be ready for use yet; before sending or receiving, you should attach connectDone and connectionLost callbacks.

#### storm.net.tcpbind(socket, port)
Binds the given active or passive SOCKET to the provided PORT.

#### storm.net.tcpconnect(socket, faddr, fport, [connectDone])
Initiates a connection using the specifed active SOCKET to the provided Foreign ADDRess and Foreign PORT.
If provided, the CONNECTDONE callback is attached to SOCKET before initiating the connection. Note that providing nil for the CONNECTDONE argument is different from not providing it; providing nil removes any existing connectDone callback attached to this socket, but omitting the argument leaves in place any existing connectDone callback.

#### storm.net.tcplistenaccept(socket, [acceptDone])
Listens for a connection using the specified passive SOCKET. Once a connection is accepted, the ACCEPTDONE callback is fired, and the passive SOCKET stops listening; if you want it to keep listening, you should call tcplistenaccept() in the ACCEPTDONE callback. If provided, the ACCEPTDONE callback is attached to SOCKET before initiating the connection. Note that providing nil for the ACCEPTDONE argument is different from not providing it; providing nil removes any existing acceptDone callback attached to this socket, but omitting the argument leaves in place any existing acceptDone callback.

#### storm.net.tcpsend(socket, buffer)
Sends the data in BUFFER on the given active SOCKET. Returns two values: (1) an error code, which is 0 on success and a POSIX errno on failure, and (2) an int that describes how the data exists in the send buffer. You need not be concerned with the second value, unless you're really trying to tune for performance. The second value is 0 if the send failed, 2 if the write was coalesced with buffer space from the previous write, and 2 if the userland buffer is reference directly by the TCP stack.

#### storm.net.tcprecv(socket, numbytes)
Receives NUMBYTES bytes from the given active SOCKET. Returns two values: (1) an error code, which is 0 on success and a POSIX errno on failure, and (2) the string of bytes that were retrieved from the socket's receive buffer. If the string is shorter than the desired length, and the error code is 0, then there were not enough bytes in the receive buffer to fulfill the request. You should try receiving the remaining data once the receive buffer is no longer empty; the application is notified of this via the recvReady callback.

### storm.net.tcpoutstanding(socket)
Returns the number of bytes currently on the socket's send queue. This may be useful if you want to make sure that the buffer does not grow too large and consume too much memory.

#### storm.net.tcpshutdown(socket, how)
Shuts down the connection corresponding to SOCKET partially or completely, according to HOW. HOW should be one of {storm.net.SHUT_RD, storm.net.SHUT_WR, or storm.net.SHUT_RDWR}. It prevents reads or writes from the socket, as specified; if writes are prevented, then this causes a FIN to be sent to connection peer, leaving the connection half-open.

#### storm.net.tcpclose(socket)
Relinquishes the specified SOCKET, releasing userland and kernel resources associated with it. The kernel will attempt to ceremoniously shut down the connection, if not already done, and will no longer fire callbacks associated with the socket. This implies that the only way the connectionLost callback will be fired in the case of a ceremonious loss of connection, is if tcpshutdown() is called and the application waits for the TCP connection to close normally.

#### storm.net.tcpabort(socket)
Unceremoniously drops the connection associated with the specified active SOCKET. Does not close the socket.

#### storm.net.tcpfd(socket)
Retrieves the TCP FD associated with SOCKET (of little practical use, but might be useful for debugging, so I'm leaving this in meanwhile).

#### storm.net.tcpsendfull(socket, buffer, callback)
The tcpsend function is a bit inconvenient for sending large amounts of data, because it needs to invoked repeatedly in an asynchronous manner using the sendDone callback. This function performs the repeated asynchronous invocation to send BUFFER on the specified active SOCKET, and invokes CALLBACK once the TCP stack has accepted responsibility for all of the data. This function uses the sendDone callback in order to do this, so any previously attached sendDone callback will not fire normally while this function is trying to send the data. However, this function will restore the previous sendDone callback right before invoking CALLBACK.

#### storm.net.tcprecvfull(socket, numbytes, callback)
The tcprecv function is a bit inconvenient for receiving large amounts of data, because it needs to invoked repeatedly in an asynchronous manner using the recvDone callback. This function performs the repeated asynchronous invocation to receive NUMBYTES from the specified active SOCKET, and invokes CALLBACK once all of the desired data has been received. This function uses the recvDone callback in order to do this, so any previously attached recvDone callback will not fire while this function is trying to receive the data. However, this function will restore the previous recvDone callback right before invoking CALLBACK.

#### storm.net.tcpisestablished(socket)
Returns whether the connection has been established (i.e., the three-way handshake has successfully completed) on the specified active SOCKET.

#### storm.net.tcphasrcvdfin(socket)
Returns whether a FIN has been received on the specified active SOCKET.

#### storm.net.tcppeerinfo(socket)
Returns the address and port of the connection peer of the specified active SOCKET.

## STORM.ARRAY

#### storm.array.create(ncount, type) -> arr object

    ncount := the number of elements (up to a max of 4KB)
    type := storm.array.{UINT8, INT8, UINT16, INT16, INT32}

Create a new array with the given type. If type is not specified it defaults to INT32.

#### storm.array.fromstr(string) -> arr object

    string := a string

Create a new uint8 array from the given string. Can be useful for decoding packet payloads.

#### arr:set(index, value) -> nil

    index := number >= 1
    value := number

Set an index in the array.

#### arr:get(index) -> number

    index := number

Get a value from the array

#### arr:get_as(type, byte_index)

    type := storm.array.{UINT8, INT8, UINT16, UINT16_BE, INT16, INT16_BE, INT32, INT32_BE}
    byte_index := offset in bytes (not count) **STARTING FROM ZERO**

This is used to cast a slice of bytes in the array to a different number type (useful for unpacking stuff from i2c or spi transactions). The _BE types are big endian.

#### arr:set_as(type, byte_index, val)

    type := storm.array.{UINT8, INT8, UINT16, UINT16_BE, INT16, INT16_BE, INT32, INT32_BE}
    byte_index := offset in bytes (not count) **STARTING FROM ZERO**
    val := the value

This is used to write a slice of bytes in the array as different number type (useful for packing stuff for i2c or spi transactions). The _BE types are big endian.

#### arr:get_length() -> number

Get the length of the array in number of elements

#### arr:get_pstring(byteindex) -> string

    byteindex := offset in bytes (not count) **STARTING FROM ZERO**

Get a pascal string from the given byte index. The first byte must be the length of the string, the remaining length bytes may contain nulls.

#### arr:set_pstring(byteindex, string) -> nil

    byteindex := offset in bytes (not count) **STARTING FROM ZERO**
    string := a string that will fit in the array, shorter than 255 bytes

Put a pascal string at the given byte index. The first byte will be the length of the string, the remaining length bytes may contain nulls.

## STORM.FLASH

#### storm.flash.write(addr, array, callback) -> nil

    addr := flash address
    array := a storm array to write
    callback := () -> nil called when done

Write a sequence of bytes to flash. Note that the sequence cannot cross a page boundary (256 bytes).

#### storm.flash.read(addr, array, callback) -> nil

    addr := flash address
    array := a storm array to read to
    callback := () -> nil called when done

Read a sequence of bytes from flash (determined by the length of the array). The sequence CAN cross a page boundary.

## STORM.AES

#### storm.aes.setkey(key) -> nil

    key := string of 32 bytes

Set the key that will be used for subsequent encrypt/decrypt operations

#### storm.aes.encrypt(iv, msg) -> encryptedstring

    iv := initialisation vector of 16 bytes
    msg := message (multiple of 16 bytes)

Encrypt a message with the given IV and the preset key, return it.

#### storm.aes.decrypt(iv, msg) -> originalmsg

    iv := initialisaton vector of 16 bytes
    msg := encrypted message

Decrypt the given message with the given IV and preset key, return it.

## STORM.SPI

#### storm.spi.init(mode, baudrate) -> nil

    mode := the SPI mode
    baudrate := what frequency to run at

Initialise the SPI bus

#### storm.spi.setcs(val) -> nil

    val := 1 or 0

Set the CS line

#### storm.spi.xfer(txarr, rxarr, callback) -> nil

    txarr := the storm array to transmit
    rxarr := the storm array to receive into
    callback := called when the transfer is complete

Transfer the TX buffer, reading into the RX buffer.

## STORM.I2C

#### storm.i2c.write(address, flags, array, callback) -> nil

    address := storm.i2c.{INT, EXT) + bus address
    flags := combination of storm.i2c.{START, RSTART, ACKLAST, STOP}
    array := a storm.array array of uint8's that is the transaction length
    callback := function(status) -> nil
        status := storm.i2c.{OK, ARBLST, ANAK, DNAK, ERR}

Perform a write transaction on the given port, to the given address, with the given contents. callback is invoked upon completion (successful or not). It is an error to call i2c.write() while another read() or write() is active.

#### storm.i2c.read(address, flags, array, callback) -> nil

    address := storm.i2c.{INT, EXT) + bus address
    flags := combination of storm.i2c.{START, RSTART, ACKLAST, STOP}
    array := a storm.array array of uint8's that is the transaction length
    callback := function(status, array) -> nil
        status := storm.i2c.{OK, ARBLST, ANAK, DNAK, ERR}
        array := the same array passed to read()

Perform a read transaction on the given port, to the given address, into the given array. callback is invoked upon completion (successful or not). It is an error to call i2c.read() while another read() or write() is active.

## STORM.BL

#### storm.bl.enable(adv_data, on_connection_changed, on_ready) -> nil

    adv_data := string less than 20 bytes
    on_connection_changed := function(connected) -> nil
        connected := bool
    on_ready := function() -> nil

Enable the Bluetooth module. This takes some time (up to a second). When it is done, the on_ready() function will be invoked. Whenever a central device connects to the Firestorm, the on_connection_changed will be invoked with true as a parameter. When the device disconnects, it will be invoked with false as a parameter. The advertisement data will be available in the advertisement and can be used to disambiguate devices.

#### storm.bl.addservice(uuid) -> svc_handle

    uuid := uint16

Add a Bluetooth Smart Service. The UUID is compressed, so for a given UUID of 0xVVVV the full UUID of the service would be 0000VVVV-0000-1000-8000-00805f9b34fb. The returned handle can be used for adding characteristics. It is an error to add more than one service with the same uuid. It is also an error to add more than 8 services. For services use id's in the range of 0x1000-0x2000.

#### storm.bl.addcharacteristic(svc_handle, uuid, on_write) -> char_handle

    svc_handle := a handle returned from storm.bl.addservice
    uuid := uint16
    on_write := function(string)

Add a characteristic to the given service. The UUID is compressed, so for a given UUID of 0xVVVV the full UUID of the service would be 0000VVVV-0000-1000-8000-00805f9b34fb. The returned handle can be used for notifications (setting the value). It is an error to add more than one characteristic with the same uuid. It is also an error to add more than 50 characteristics in total (over all services). The created characteristic will be writable by clients, and the on_write function will be invoked with the new value whenever the characteristic is written to. Note that it is an error to attempt to add a characteristic to a service if it was not the most recently added service.

#### storm.bl.notify(char_handle, data) -> nil

    char_handle := a handle from storm.bl.addcharacteristic
    data := a string, less than 20 characters long

Write to a characteristic. Any connected clients that are subscribed to notifications will receive one and any future reads of the characteristic will yield the new value.
