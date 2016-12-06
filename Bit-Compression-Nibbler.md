# Bit Compression: Nibbler

This page describes one of multiple potentially useful bit-level compression schemes.

`Nibbler` is a somewhat traditional schema in which runs of `0`s and `1`s are compressed.
It is:

* Run-length based approach
* Byte-aligned (only "all 0s" (0x00) and "all1s" (0xFF) bytes checked) input
    * but encoding uses "nibble-alignment", units of 4 bits, to optimize short run length indiciators
