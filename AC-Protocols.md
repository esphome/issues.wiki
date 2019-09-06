AC Protocols
------------

As there are many AC protocols out there, this list intent is to avoid implementing the same protocol more than once, and quickly find if a protocol is already implemented.

| ESPHome | Bit length | Template | Other names
|--|--|--|--|
| Coolix | 4 bytes - 32 bits | 0xB2__ __tm |
| Tcl112 | 14 bytes - 112 bits | 0x23CB ____ | Fuego
| Yashima | 9 bytes - 72 bits | 0xmmtt ff03 tt__ FFFF CF
| Toshiba | 9 bytes - 72 bits | 0x4FB0 C03F 80t_ mf__ ss
| Mitsubishi | 18 bytes | 0x23CB 2601 00mm mmtt 00ff 6100 0000 1040 00ss

Template: fixed and variable info here:

| 0-9 A-F | fixed info |
|--|--|
| m | mode |
| t | temp |
| f | fan |
| s | checksum |
| _ | unknown |


