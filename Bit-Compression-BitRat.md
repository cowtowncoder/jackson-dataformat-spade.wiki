# Bit Compression: BitRat

This page describes one of multiple potentially useful bit-level compression schemes.

`BitRat` is slightly different approach and does NOT employ the usual run-length approach.
Rather it could be thought of as a very simple fractal approach; or perhaps bit-valued [Merkle Tree](https://en.wikipedia.org/wiki/Merkle_tree).
The basic idea is that starting at the lowest level a check is made for "all 0s" (0x00) and "all 1s" (0xFF) bytes -- or, more precisely, sequences of these -- and only bytes that are NOT such "all Xs" are included in output.
At higher level bitmasks are used to indicate which lower-level sequences need encoding (ones that are not "all Xs") and which do not (ones that are "all Xs" runs). This process may be repeated arbitrary number of levels -- doing this increases efficiency of encoding for highly-compressible cases -- but for practical reasons `BitRat` chooses block size of 512 bytes, with 3 levels of encoding and resulting of a single marker byte (kind of level 4).

## Alternative parameterization

Instead of considering lowest level to be bytes, it would be possible to use 16- or 32-bit sequences: this would improve speed with some size overhead for non-compressing cases. It may be worth experimenting with performance to see if 32-bit approach, in particular, would be enough faster to warrant consideration.



