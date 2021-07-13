Welcome to the lm4flash-rs wiki!

# ICDI commands

It seems that ICDI uses a subset of the commands found at https://sourceware.org/gdb/onlinedocs/gdb/Packets.html

## commands
### Setup and ctrl
`qSupported` -> `PacketSize=1828;qXfer:memory-map:read+` initializes the interface. Note that the PacketSize is a hexadecimal number.

`qXfer` -> Sends the memory layout as xml, with trailing NUL after the checksum

### Flash programming
`vFlashWrite:{address:08x}:<escaped data>` -> writes data to flash at given address

`vFlashErase:{address:08x},{len:08x}` -> erase a flash page. send 0,0 to erase the entire flash

`vFlashDone` -> 

`vCont?` ->

### Debug
send qSupported before using

`?` -> `S00` halts core

`c` -> core run

`s` -> core step

`g` -> read all core registers

`i` ->

`m{:x},{length:x}` -> like `x`, but the meory is returned hex encoded, instead of as raw LE bytes.

`p{register:x}` -> read register

`P{register:x}=<hexify> -> write register

`x{address:08x},{length:08x}` -> <esacped data> read memory

`X{address:08x},{length:08x}:<escaped data>` -> write memory

`z{int}` ->

`Z1,{:x},` -> 

## rCmd - Remote commands?
These are sent hex encoded, with qRcmd

`version` -> returns the FW version of the ICDI controller

`dfu-update` -> 

- `debug unlock` -> clears all flash and user settings, device as new. GDBUnlock.
- `debug hreset` -> hardware reset. Resumes execution. GDBHardwareReset.
- `debug creset` -> core reset. Suspends execution. GDBCoreReset.
- `debug sreset` -> system reset. Suspends execution. GDBSystemReset.
- `debug mode` ->
- `debug disable` ->
- `debug speed` ->
- `debug trace` ->

- `set resettype` ->
- `set vectorcatch` ->
- `set stepirq` ->
- `set xtal` ->

- `mfg getu0` -> 
- `mfg getu1` -> 
- `mfg setu0` -> 
- `mfg setu1` -> 
### Init
`debug clock {:c}` -> `OK` where c is an actual byte value in [0-4]. Sent during init. GDBClock
```
freq > 750 kHz -> 0
freq > 300 kHz -> 1
freq > 200 kHz -> 2
freq > 150 kHz -> 3
freq < 150 kHz -> 4 
```

### Close
`debug disable` -> sent when closing the interface. GDBClose.

`set vectorcatch 0` -> GDBClose

# JTAG / ARM references
Debog register E000EDF4 https://developer.arm.com/documentation/ddi0439/b/Debug/About-debug/Debug-register-summary