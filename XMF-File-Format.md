:warning: This is an on-going reverse engineering effort.

The original game uses a custom tracker file format (a file containing audio samples and instructions on when and how modulated to play them).

# File format

## Sample start offset

It is computed from the bytes of the file:

```
sample_start_offset = (bytes[0x1101] + 1) * (bytes[0x1102] + 1) * 0x180 + 0x1103 + (bytes[0x1101] + 1);
```
Not sure what 0x1101 and 0x1102 means exactly. Maybe `sample count - 1` and `track column -1`?

There are `sample_count` bytes starting at 0x1103. Not sure what these are.

## Sample end offset

1. Seek to offset 10
2. Set max_offset = 0
3. Read 3 bytes (little endian) as offset value (24 bit) -> ith_offset
4. Read 13 bytes (discard)
5. max_offset = max(max_offset, ith_offset)
6. loop 256 times to 3

```
sample_end_offset = sample_start_offset + max_offset
```

Next, the code adds 15 to `sample_end_offset`?

## Sample registry

```
// Sample 1 data
0007 Start (3 bytes, little endian)
000A End (3 bytes, little endia)
// Sample 2 data
0017 Start
001A End
// ....
// up to 255
```