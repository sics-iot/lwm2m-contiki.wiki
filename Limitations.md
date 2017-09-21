## LWM2M / CoAP
- number of observers significantly limited by the current CoAP implementation
- observers lack support for setting attributes such as pmax/pmin, etc.
- multi-server support is not tested.
- Block1 support is limited to one single simultaneous block1 transfer at the moment.
- version support on objects

## DTLS
- needs improved support for embedded system with significant resource limitations (needs testing on device such as CC2538 or similar)
- still not 100% standalone from IP / UDP (needs to work over any type of connection including a serial link).

 