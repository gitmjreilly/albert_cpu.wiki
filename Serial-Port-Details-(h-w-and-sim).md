# Serial Port Details
The serial port has 1KB transmit and receive fifo's.
It is accessed like a memory device.
In h/w this means serial port is memory mapped.
In Sim this means it has the same read/write signature as other memory objects.

The serial port has a series of addresses.
Reading
* address 0 <- data from receive fifo
* address 1 0x0001 transmitter is AVAILABLE; 0x0002 received data is AVAILABLE
* address 2 0x0001 transmitter is EMPTY

Home: [Home]([Home])
