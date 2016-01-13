## Spade format Home

This wiki is the starting point for documentation about Spade data format, along with the reference implementation (code of this github repo). In future these two parts may be separated; for now that is the most convenient arrangement.

## Format spec

(note: what follows is a stream of consciousness summary of thoughts, not yet fully thought out)

### Superstructure

At very high level, structure would consist of a sequence of simple marker ("magic cookie"), followed by one or more "chunks" of data. Use of embedded markers is allowed to make it possible to simply append encoded files which start with marker; use of embedded markers is optional.

Both textual and binary encodings require use of leading marker; markers differ to allow auto-detection of encoding. Markers are 4 bytes long in both cases, and do not contain any information, even versioning.

* Textual format: marker of `SPA\n` (letters `S`, `P`, `A` followed by Unix linefeed)
* Binary format: marker of `SPA\0` (letters `S`, `P`, `A` followed by "null byte")

### Chunks, logical content

Superstructure for chunks is, if thought of as JSON content (which is likely to be the "native" encoding for Textual Spade, since it is used for embedded Objects, Arrays?), a 

```
// note: first, header line is NOT split across lines
[[200, "siib", ["name","age","id","married"] ],
  ^^ row count 
      ^^^ column types, char per column
                ^^^ column names
 [ "Xp0fx...", "Bob", "Billy", "Helena", ... ]
    ^^^ existence flags for column #1, encoded as base64
                ^^^ all existing values for column #1 (no entry for 'missing')
```




