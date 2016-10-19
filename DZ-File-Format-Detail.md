# DZ File Format Detail

Documenting what is known about the file format by people outside of LG.  The layout of the structure is in libexec/dz.py

## File Header Format

        _dz_format_dict = OrderedDict([
                ('header',      ('4s',   False)),       # magic number
                ('formatMajor', ('I',    False)),       # always 2 in LE
                ('formatMinor', ('I',    False)),       # always 1 in LE
                ('reserved0',   ('I',    True)),        # format patchlevel?
                ('device',      ('32s',  True)),
                ('version',     ('144s', True)),        # "factoryversion"
                ('chunkCount',  ('I',    False)),
                ('md5',         ('16s',  False)),       # MD5 of chunk headers
                ('unknown0',    ('I',    False)),
                ('reserved1',   ('I',    True)),        # currently always zero
                ('reserved4',   ('H',    True)),        # currently always zero
                ('unknown1',    ('16s',  False)),       # unknown (and need to know!)
                ('unknown2',    ('50s',  False)),       # Id? windows thing?
                ('build_type',  ('20s',  True)),        # "user"???
                ('unknown3',    ('4s',   False)),       # version code?  CRC?
                ('androidVer',  ('10s',  True)),        # Android ver, optional
 () #anti-rollback minimum date? absent from Lollipop, "122142720" on all other V10
                ('oldDateCode', ('10s',  True)),        # prior firmware date?
                ('reserved5',   ('I',    True)),        # currently always zero
                ('unknown4',    ('I',    False)),       # sometimes 256?
                ('pad',         ('172s', True)),        # currently always zero
        ])

Many of these fields are totally unknown to me.  The comments are guesses based on examination of samples.

"chunkCount" is known to be a 4-byte little-endian value counting the number of chunks in the file (see below for format).  "md5" is known to be the MD5 hash of all the chunk headers concatenated together.  "version" is known to be identical to the on-device Android property "ro.lge.factoryversion" (safe to copy).  androidVer is a text indication of Android version, "6.0" and "6.0.1" have been observed.

## Chunk Format

        _dz_format_dict = OrderedDict([
                ('header',      ('4s',   False)),       # magic number
                ('sliceName',   ('32s',  True)),        # name of our slice
                ('chunkName',   ('64s',  True)),        # name of our chunk
                ('targetSize',  ('I',    False)),       # bytes of target area
                ('dataSize',    ('I',    False)),       # amount of compressed
                ('md5',         ('16s',  False)),       # MD5 of target image
                ('targetAddr',  ('I',    False)),       # first block to write
                ('trimCount',   ('I',    False)),       # blocks to TRIM before
                ('pass',       ('I',    True)),         # pass to write chunk
                ('crc32',       ('I',    False)),       # CRC32 of target image
                ('pad',         ('372s', True)),        # currently always zero
        ])

This is the format of the header for a chunk.  The header is a total of 512 bytes long, all of which are included in the header's md5 checksum (even the zero pad bytes).

0. "header" is the magic number "\x32\x96\x18\x74".
1. "sliceName" is a name for the slice/partition, generally same as what the GPT has
2. "chunkName" is a name for the chunk, generally sliceName + "_" + str(<starting block>) + ".bin", a chunk with a name ending with ".img" the significance of this chunk is not yet analyzed
3. "targetSize" is a 4-byte integer counting how long the uncompressed data is, always a multiple of 512
4. "dataSize" is the number of bytes of zlib-compressed data following the header (seek this far to next header)
5. "md5" is the MD5 checksum of the chunk data once **uncompressed** (does not include wiped blocks)
6. "targetAddr" specifies the block the output data starts at (multiply by 512 and start writing there for a full image of the device)
7. "wipeCount" appears to list a number of blocks that should be wiped (TRIM?) prior to writing the data to the device
8. "pass" indicates what order to write this chunk in, I suspect LG's tools write all chunks with order==0, ensure the data is actually written, then move on to chunks with order==1, until the maximum order is reached (could also be the reverse)
9. "crc32" is the CRC32 of the chunk data once **uncompressed** (does not include wiped blocks)
10. "pad" is currently always zero, believed reserved for future use