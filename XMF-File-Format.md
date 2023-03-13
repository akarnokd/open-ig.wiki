:warning: This is an on-going reverse engineering effort.

The original game uses a custom tracker file format (a file containing audio samples and instructions on when and how modulated to play them).

# File format

## Main file structure

| Offset | Description |
|--------|-------------|
| 0x000000   | Version number? |
| 0x000001 .. 0x001000 | 256 x 16 bytes of audio sample registry. See [Sample registry](#sample-registry). |
| 0x001001 .. 0x001100 | 256 tracker section ids, an FF indicates end of sections and where to loop back |
| 0x001101 | `sample_count` - 1 |
| 0x001102 | `tracker_section_count` - 1 |
| 0x001103 .. + `sample_count` | Sample control bytes? |
| 0x001103 + `sample_count` .. + `sample_count` * `tracker_section_count` * 0x180 | The tracker instruction bytes. See [Tracker Instructions](#tracker-instruction-bytes) |
| 0x001103 + `sample_count` + `sample_count` * `tracker_section_count` * 0x180 .. EOF | The audio sample bytes. [Sample registry](#sample-registry) to calculate boundaries. |

## Sample registry

| Offset | Description |
|--------|-------------|
| 0x00 .. 0x02 | 3 bytes of offset 1, little endian |
| 0x03 .. 0x05 | 3 bytes of offset 2, little endian |
| 0x06 .. 0x08 | 3 bytes of offset 3, little endian |
| 0x09 .. 0x0B | 3 bytes of offset 4, little endian |
| 0x0C | Some flag |
| 0x0D | Another flag |
| 0x0E .. 0x0F | Sample frequency in Hz |

A `sample_size` is `offset 4` - `offset 3`.

The first sample starts at file offset `0x1103` + `sample_count` + `sample_count` * `tracker_section_count` * `0x180`.

The next samle starts after the first sample's `sample_size` bytes.

:question: My best guess is that `offsetX` are used as where to upload and locate the samples in the Gravis Ultrasound memory (or its Sound Blaster Emulation?).

## Tracker instructions

A tracker is built up from sections. One section is `sample_count` * 6 * `0x180` bytes long. So one section holds `0x180` rows of instructions. Each row has 6 parameters for each `sample_count` samples.

| Offset | Description |
|--------|-------------|
| 00 | Frequency shift indicator (i.e., note?) |
| 01 | Sample number (1-based) |
| 02 | Function 1 |
| 03 | Function 2 |
| 04 | Function 2 Subfunction |
| 05 | Function 1 Subfunction |
