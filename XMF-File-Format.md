:warning: This is an on-going reverse engineering effort.

The original game uses a custom tracker file format (a file containing audio samples and instructions on when and how modulated to play them).

# File format

## Sample start offset

It is computed from the bytes of the file:

```
sample_start_offset = (bytes[0x1101] + 1) * (bytes[0x1102] + 1) * 0x180 + 0x1103 + (bytes[0x1101] + 1);
```
Not sure what 0x1101 and 0x1102 means exactly. Maybe `sample count - 1` and `track column -1`?

Also there is a calculation that seeks into the file:

```
seek_target = 10 * ((bytes[0x1101] + 1) * 256 + (bytes[0x1102] + 1))
```

Then reads 16 bytes (b0, b1, b2, ...) and calculates

```
sample_start_offset = Max(sample_start_offset, b0 + b1 * 256 + b2 * 65536)
```

doing this 256 times.

*this makes no sense because the `seek_target` points into somewhere the instruction list or the sample bytes, not offsets*