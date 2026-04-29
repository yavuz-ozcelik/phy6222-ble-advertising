# PHY6222 BLE Advertising — HELLO_PHY6222

Modified pvvx/THB2 to broadcast "HELLO_PHY6222" as the BLE advertising payload.

## Changes (2 files)

**`bthome_phy6222/source/bthome_beacon.c`** — Replaced `bthome_data_beacon()` body. 
Now writes a fixed "HELLO_PHY6222" string using `GAP_ADTYPE_FLAGS` and 
`GAP_ADTYPE_LOCAL_NAME_COMPLETE` instead of BTHome sensor data.

**`bthome_phy6222/source/thb2_main.c`** — Added one line inside 
`SimpleBLEPeripheral_Init()` to populate the advertising buffer at boot:
```c
gapRole_AdvertDataLen = bthome_data_beacon((void *)gapRole_AdvertData);
```

## Build Status
Compiles successfully with arm-none-eabi-gcc 15.2.1 on macOS.

## Test Status
Not tested on hardware (flashing issues on macOS — see notes).

## Author
Yavuz Özçelik (yavuz@mimiq.io)
