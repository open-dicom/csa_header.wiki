# Technical Reference: CSA Headers

> **Audience:** Developers and researchers
>
> **Difficulty:** Intermediate to Advanced
>
> **Estimated reading time:** 30 minutes

This page provides comprehensive technical specifications for CSA (Common Siemens Architecture) headers found in Siemens MRI DICOM files.

---

## Table of Contents

- [What Are CSA Headers?](#what-are-csa-headers)
- [DICOM Tag Specifications](#dicom-tag-specifications)
- [Binary Format Specifications](#binary-format-specifications)
  - [Format Detection](#format-detection)
  - [CSA1 Format (Legacy)](#csa1-format-legacy)
  - [CSA2 Format (Modern)](#csa2-format-modern)
  - [Format Comparison](#format-comparison)
- [ASCCONV Protocol Format](#ascconv-protocol-format)
  - [Hungarian Notation](#hungarian-notation)
  - [Automatic Parsing](#automatic-parsing)
- [See Also](#see-also)

---

## What Are CSA Headers?

CSA (Common Siemens Architecture) headers are **proprietary binary data structures** embedded in Siemens MRI DICOM files as private tags. They encode acquisition and protocol parameters that are not available in standard DICOM tags.

```mermaid
flowchart TD
    A[Siemens DICOM File] --> B[Standard DICOM Tags]
    A --> C[Private CSA Tags 0x0029]

    C --> D[0x0029,1010<br/>Series Header Info]
    C --> E[0x0029,1020<br/>Image Header Info]

    D --> F[Binary CSA Format]
    E --> F

    F --> G[Parsed Tags Dictionary]

    G --> H[Slice Timing]
    G --> I[B-values & Gradients]
    G --> J[ASCCONV Protocol]
    G --> K[Acquisition Parameters]

    style A fill:#e1f5ff
    style C fill:#fff4e1
    style F fill:#ffe1e1
    style G fill:#e8f5e9
```

**Key Characteristics:**
- **Binary encoding** with embedded null-terminated strings
- **Little-endian** byte ordering (always)
- **4-byte alignment** for all data structures
- **Two format versions**: CSA1 (legacy) and CSA2 (modern with 'SV10' identifier)

---

## DICOM Tag Specifications

CSA header information is distributed across several private tags in the `(0029, xxxx)` range:

| Tag | Name | VR | Description |
|-----|------|-----|-------------|
| `(0029, 1008)` | CSA Image Header Type | OB | Usually 'IMAGE NUM 4' |
| `(0029, 1009)` | CSA Image Header Version | OB | Version string, e.g., '20100114' |
| **`(0029, 1010)`** | **CSA Series Header Info** | **OB** | **Primary series-level header data** |
| `(0029, 1018)` | CSA Series Header Type | OB | Usually 'MR' |
| `(0029, 1019)` | CSA Series Header Version | OB | Version string, e.g., '20100114' |
| **`(0029, 1020)`** | **CSA Image Header Info** | **OB** | **Primary image-level header data** |

> [!NOTE]
> Both CSA Series Header Info `(0029, 1010)` and CSA Image Header Info `(0029, 1020)` use the same binary format structure. They differ only in content, not structure.

### Header Hierarchy

#### Series Header `(0029, 1010)`
**Contains parameters that apply to the entire acquisition series:**

| Parameter Category | Example Tags | Use Case |
|-------------------|--------------|----------|
| **Slice Timing** | `MosaicRefAcqTimes` | fMRI preprocessing |
| **Mosaic Info** | `NumberOfImagesInMosaic` | Multi-slice reconstruction |
| **Phase Encoding** | `PhaseEncodingDirectionPositive` | Distortion correction |
| **Complete Protocol** | `MrPhoenixProtocol` | QA and verification |
| **Acquisition Settings** | `TransmitterCalibration` | Technical QA |

#### Image Header `(0029, 1020)`
**Contains parameters specific to individual images:**

| Parameter Category | Example Tags | Use Case |
|-------------------|--------------|----------|
| **Diffusion** | `B_value`, `DiffusionGradientDirection` | DTI/DWI analysis |
| **Slice Position** | `SlicePosition_PCS` | Spatial localization |
| **ICE Program** | `ImaAbsTablePosition` | Low-level reconstruction |
| **Gradient Info** | `ReadoutGradientAmplitude` | Technical analysis |

---

## Binary Format Specifications

### Format Detection

The `csa_header` library automatically detects the format version:

```mermaid
flowchart LR
    A[Raw Bytes] --> B{First 4 bytes<br/>== 'SV10'?}
    B -->|YES| C[CSA2 Format<br/>Modern]
    B -->|NO| D[CSA1 Format<br/>Legacy]

    C --> E[Read 16-byte header]
    D --> F[Read 8-byte header]

    E --> G[Parse tags]
    F --> G

    style A fill:#e1f5ff
    style C fill:#c8e6c9
    style D fill:#fff9c4
    style G fill:#e8f5e9
```

**Detection algorithm:**
```python
# Automatic detection in CsaHeader class
def _detect_format(self, raw_bytes: bytes) -> str:
    if raw_bytes[:4] == b'SV10':
        return 'CSA2'
    else:
        return 'CSA1'
```

### General Properties

| Property | Value | Notes |
|----------|-------|-------|
| **Endianness** | Little-endian | Always, regardless of platform |
| **Alignment** | 4-byte boundaries | All structures padded to 4 bytes |
| **Encoding** | Binary with C strings | Null-terminated strings embedded |
| **Tag Count** | 1-128 | Validation: must be in this range |

---

## CSA1 Format (Legacy)

> [!NOTE]
> CSA1 is the legacy format found in older Siemens scanners. Modern scanners use CSA2, but both are parsed identically by `csa_header`.

### Memory Layout

```
Byte:     0    1    2    3    4    5    6    7    8    ...
         ┌────┬────┬────┬────┬────┬────┬────┬────┬────┐
Header:  │  n_tags (uint32)  │  unused (77)   │ Tags...│
         └────┴────┴────┴────┴────┴────┴────┴────┴────┘
              4 bytes              4 bytes
```

### Header Structure (8 bytes)

| Field | Type | Offset | Size | Description | Validation |
|-------|------|--------|------|-------------|------------|
| `n_tags` | uint32 | 0 | 4 bytes | Number of tags | 1 ≤ n_tags ≤ 128 |
| `unused` | uint32 | 4 | 4 bytes | Reserved field | Typically 77 |

### Tag Structure (84 bytes per tag)

```
Byte:     0              64   68   72   76   80   84
         ┌────────────────┬───┬───┬───┬───┬───┐
Tag:     │ name (char[64])│vm │vr │sdt│nit│chk│
         └────────────────┴───┴───┴───┴───┴───┘
              64 bytes      4B  4B  4B  4B  4B
```

| Field | Type | Offset | Size | Description |
|-------|------|--------|------|-------------|
| `name` | char[64] | 0 | 64 bytes | Null-terminated tag name |
| `vm` | int32 | 64 | 4 bytes | Value multiplicity |
| `vr` | char[4] | 68 | 4 bytes | Value representation (3 chars + null) |
| `syngodt` | int32 | 72 | 4 bytes | Syngo data type |
| `nitems` | int32 | 76 | 4 bytes | Number of items in this tag |
| `check_bit` | int32 | 80 | 4 bytes | Check value (77 or 205) |

**Value Representation (VR) Codes:**

| VR Code | Type | Python Type | Example |
|---------|------|-------------|---------|
| `IS` | Integer String | `int` | `"42"` → `42` |
| `DS` | Decimal String | `float` | `"3.14"` → `3.14` |
| `FD` | Floating Point Double | `float` | 64-bit float |
| `FL` | Floating Point | `float` | 32-bit float |
| `SS` | Signed Short | `int` | 16-bit signed |
| `US` | Unsigned Short | `int` | 16-bit unsigned |
| `SL` | Signed Long | `int` | 32-bit signed |
| `UL` | Unsigned Long | `int` | 32-bit unsigned |

### Item Structure (16 bytes + data per item)

```
Byte:     0    4    8   12   16              16+len
         ┌────┬────┬────┬────┬──────────────────┐
Item:    │xx[0]│xx[1]│xx[2]│xx[3]│   value bytes   │
         └────┴────┴────┴────┴──────────────────┘
          4B   4B   4B   4B      variable length
```

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `xx[0]` | int32 | 4 bytes | **Modified item length** (includes padding) |
| `xx[1]` | int32 | 4 bytes | Additional metadata |
| `xx[2]` | int32 | 4 bytes | Additional metadata |
| `xx[3]` | int32 | 4 bytes | Additional metadata |
| `value` | uint8[] | variable | Item value bytes |

**Length Calculation for CSA1:**

```python
# CSA1: Length requires offset calculation
item_len = xx[0] - (nitems - item_index) * 4
```

> [!IMPORTANT]
> In CSA1, the `xx[0]` value includes padding for subsequent items. You must subtract the offset for remaining items to get the actual value length.

**Example:**
```python
# Tag with 3 items, processing item 0
xx = [52, 12, 0, 0]  # First item's metadata
nitems = 3
item_index = 0

# Calculate actual length
item_len = 52 - (3 - 0) * 4  # = 52 - 12 = 40 bytes
```

---

## CSA2 Format (Modern)

> [!TIP]
> CSA2 is the modern format (2010+) used by current Siemens scanners. It's identified by the 'SV10' magic number and has simpler item length calculation.

### Memory Layout

```
Byte:     0    4         8   12   16   ...
         ┌────┬────────┬────┬────┬────┐
Header:  │SV10│unused1 │ntag│ 77 │Tags│
         └────┴────────┴────┴────┴────┘
          4B     4B      4B   4B
         [Magic Number]
```

### Header Structure (16 bytes)

| Field | Type | Offset | Size | Description | Validation |
|-------|------|--------|------|-------------|------------|
| `hdr_id` | char[4] | 0 | 4 bytes | **Magic: 'SV10'** | Must equal 'SV10' |
| `unused1` | uint8[4] | 4 | 4 bytes | Unused bytes | Ignored |
| `n_tags` | uint32 | 8 | 4 bytes | Number of tags | 1 ≤ n_tags ≤ 128 |
| `unused2` | uint32 | 12 | 4 bytes | Reserved | Typically 77 |

### Tag Structure (84 bytes per tag)

**Identical to CSA1** - see CSA1 tag structure above.

### Item Structure (16 bytes + data per item)

```
Byte:     0    4    8   12   16              16+len
         ┌────┬────┬────┬────┬──────────────────┐
Item:    │xx[0]│LEN │xx[2]│xx[3]│   value bytes   │
         └────┴────┴────┴────┴──────────────────┘
          4B   4B   4B   4B      variable length
              ^^^^
            Direct length!
```

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `xx[0]` | int32 | 4 bytes | Additional metadata |
| `xx[1]` | int32 | 4 bytes | **Actual item length** (direct!) |
| `xx[2]` | int32 | 4 bytes | Additional metadata |
| `xx[3]` | int32 | 4 bytes | Additional metadata |
| `value` | uint8[] | variable | Item value bytes |

**Length Calculation for CSA2:**

```python
# CSA2: Direct length, no calculation needed!
item_len = xx[1]
```

> [!NOTE]
> CSA2 simplifies parsing by storing the item length directly in `xx[1]`. No offset calculation is required.

**Example:**
```python
# CSA2 item
xx = [0, 40, 0, 0]  # Second value is direct length

# No calculation needed!
item_len = 40  # bytes
```

---

## Format Comparison

| Feature | CSA1 (Legacy) | CSA2 (Modern) |
|---------|---------------|---------------|
| **Identifier** | None | **'SV10'** magic number |
| **Header Size** | 8 bytes | 16 bytes |
| **Item Length** | `xx[0] - offset` | **`xx[1]` directly** |
| **Parsing Complexity** | Requires offset calculation | Simple direct read |
| **First Seen** | Early 2000s | ~2010+ |
| **Tag Structure** | 84 bytes | 84 bytes (identical) |
| **Endianness** | Little-endian | Little-endian |
| **Alignment** | 4-byte | 4-byte |

**Visual Comparison:**

```mermaid
flowchart TB
    subgraph CSA1["CSA1 (Legacy)"]
        A1[8-byte header] --> B1[Tags 84 bytes each]
        B1 --> C1["Items: xx[0] - offset"]
    end

    subgraph CSA2["CSA2 (Modern)"]
        A2["16-byte header<br/>'SV10' identifier"] --> B2["Tags 84 bytes each<br/>same as CSA1"]
        B2 --> C2["Items: xx[1] direct length"]
    end

    style CSA1 fill:#fff9c4
    style CSA2 fill:#c8e6c9
```

> [!TIP]
> **For library users:** You don't need to worry about format differences! The `CsaHeader` class automatically detects and handles both formats identically.

---

## ASCCONV Protocol Format

### What is ASCCONV?

**ASCCONV (ASCII Conversion)** is a text-based format embedded within CSA headers (usually in the `MrPhoenixProtocol` tag) that contains the **complete scanner protocol** as a hierarchical configuration.

```mermaid
flowchart LR
    A[CSA Header] --> B[MrPhoenixProtocol Tag]
    B --> C[Raw Text String]
    C --> D{Parse ASCCONV}
    D --> E[### ASCCONV BEGIN ###]
    D --> F[Parameter assignments]
    D --> G[### ASCCONV END ###]

    F --> H[Nested Dictionary]

    H --> I[Timing: TR, TE]
    H --> J[Diffusion: b-values]
    H --> K[Slices: thickness]
    H --> L[Sequence: protocol name]

    style A fill:#e1f5ff
    style C fill:#fff4e1
    style H fill:#e8f5e9
```

**The ASCCONV section contains hundreds of parameters:**

| Category | Examples | Purpose |
|----------|----------|---------|
| **Timing** | `alTR[0]`, `alTE[0]`, `alTI[0]` | Repetition/echo/inversion times |
| **Spatial** | Slice thickness, FOV, resolution | Geometric parameters |
| **Diffusion** | `sDiffusion.lDiffDirections` | DTI/DWI configuration |
| **Parallel Imaging** | GRAPPA factor, acceleration | Reconstruction settings |
| **Sequence** | `tSequenceFileName`, pulse params | Acquisition details |
| **Hardware** | Coil config, transmit settings | System parameters |

### Hungarian Notation

ASCCONV uses **Hungarian notation** to prefix variable names with type indicators:

| Prefix | Type | Example | Python Equivalent |
|--------|------|---------|-------------------|
| `l` | Long integer | `lRepetitions = 180` | `int` |
| `d` | Double precision | `dReadoutFOV = 230.0` | `float` |
| `s` | Structure (object) | `sDiffusion.lDiffDirections` | `dict` |
| `a` | Array | `alTR[0] = 2000` | `list` |
| `b` | Boolean | `bEddyCurrentComp = 1` | `bool` (as int) |
| `u` | Unsigned integer | `ulVersion = 51130001` | `int` |
| `t` | Text/string | `tSequenceFileName = "ep2d"` | `str` |

### ASCCONV Structure Example

```text
### ASCCONV BEGIN ###
ulVersion = 51130001
tSequenceFileName = "%CustomerSeq%\ep2d_bold"

# Simple values
alTR[0] = 2000
alTE[0] = 30
adFlipAngleDegree[0] = 90

# Nested structures
sDiffusion.lDiffDirections = 64
sDiffusion.lDiffWeightings = 2
sDiffusion.alBValue[0] = 0
sDiffusion.alBValue[1] = 1000

# Deeply nested
sSliceArray.lSize = 36
sSliceArray.asSlice[0].dThickness = 3.0
sSliceArray.asSlice[0].dPhaseFOV = 230.0
sSliceArray.asSlice[0].dReadoutFOV = 230.0
### ASCCONV END ###
```

**Parsed Python representation:**

```python
{
    'ulVersion': 51130001,
    'tSequenceFileName': '%CustomerSeq%\\ep2d_bold',
    'alTR': [2000],
    'alTE': [30],
    'adFlipAngleDegree': [90.0],
    'sDiffusion': {
        'lDiffDirections': 64,
        'lDiffWeightings': 2,
        'alBValue': [0, 1000]
    },
    'sSliceArray': {
        'lSize': 36,
        'asSlice': [
            {
                'dThickness': 3.0,
                'dPhaseFOV': 230.0,
                'dReadoutFOV': 230.0
            }
        ]
    }
}
```

### Automatic Parsing

The `csa_header` library **automatically parses ASCCONV** when encountering protocol tags:

**Tags containing ASCCONV:**
- `MrPhoenixProtocol` (most common)
- `MrProtocol` (older scanners)

**Parsing algorithm:**

```mermaid
flowchart TD
    A[Raw Protocol String] --> B{"Contains<br/>'### ASCCONV BEGIN ###'?"}
    B -->|NO| C[Return raw string]
    B -->|YES| D[Extract ASCCONV section]

    D --> E[Parse line by line]

    E --> F{Line type?}
    F -->|Simple| G["param = value"]
    F -->|Array| H["param[index] = value"]
    F -->|Structure| I["struct.param = value"]
    F -->|Nested| J["struct.array[i].param = value"]

    G --> K[Add to dict]
    H --> K
    I --> K
    J --> K

    K --> L[Return nested dict]

    style A fill:#e1f5ff
    style D fill:#fff4e1
    style L fill:#e8f5e9
```

**Parsing features:**

1. ✅ **Arrays**: `alTR[0] = 2000` → `{'alTR': [2000]}`
2. ✅ **Structures**: `sDiffusion.lDiffDirections = 64` → `{'sDiffusion': {'lDiffDirections': 64}}`
3. ✅ **Nested arrays**: `sSliceArray.asSlice[0].dThickness = 3.0`
4. ✅ **Type conversion**: Strings, integers, floats automatically converted
5. ✅ **Quoted strings**: Handles `"value"` and `"path\with\escapes"`

**Usage example:**

```python
# The protocol is automatically parsed!
series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()

# Access parsed ASCCONV
protocol = series_info.get('MrPhoenixProtocol', {}).get('value', {})

if protocol:
    # Access timing parameters
    tr = protocol['alTR'][0]  # ms
    te = protocol['alTE'][0]  # ms

    # Access nested diffusion parameters
    if 'sDiffusion' in protocol:
        n_dirs = protocol['sDiffusion']['lDiffDirections']
        bvalues = protocol['sDiffusion'].get('alBValue', [])

        print(f"TR: {tr} ms, TE: {te} ms")
        print(f"Diffusion: {n_dirs} directions")
        print(f"B-values: {bvalues}")
```

**Output:**
```
TR: 2000 ms, TE: 30 ms
Diffusion: 64 directions
B-values: [0, 1000]
```

---

## Common Parameter Reference

### Timing Parameters

| Parameter | Type | Units | Description |
|-----------|------|-------|-------------|
| `alTR[0]` | long | ms | Repetition time |
| `alTE[0]` | long | ms | Echo time |
| `alTI[0]` | long | ms | Inversion time |
| `lAverages` | long | count | Number of averages |

### Spatial Parameters

| Parameter | Type | Units | Description |
|-----------|------|-------|-------------|
| `sSliceArray.lSize` | long | count | Number of slices |
| `sSliceArray.asSlice[n].dThickness` | double | mm | Slice thickness |
| `sSliceArray.asSlice[n].dPhaseFOV` | double | mm | Phase FOV |
| `sSliceArray.asSlice[n].dReadoutFOV` | double | mm | Readout FOV |

### Diffusion Parameters

| Parameter | Type | Units | Description |
|-----------|------|-------|-------------|
| `sDiffusion.lDiffDirections` | long | count | Number of gradient directions |
| `sDiffusion.lDiffWeightings` | long | count | Number of b-values |
| `sDiffusion.alBValue[n]` | long | s/mm² | B-value for weighting n |
| `sDiffusion.dsScheme` | string | - | Diffusion scheme name |

### Sequence Parameters

| Parameter | Type | Units | Description |
|-----------|------|-------|-------------|
| `tSequenceFileName` | string | - | Pulse sequence file |
| `tProtocolName` | string | - | Protocol name |
| `adFlipAngleDegree[0]` | double | degrees | Flip angle |

---

## See Also

### User Documentation
- **[[Quick Start]]** - Get started with CSA parsing in 5 minutes
- **[[User Guide]]** - Practical examples and workflows
- **[[Integration with NiBabel]]** - Neuroimaging pipeline integration

### Reference
- **[[Glossary]]** - Definitions of technical terms
- **[[Troubleshooting]]** - Common issues and solutions
- **[[References]]** - External resources and specifications

### External Resources
- **[NiBabel CSA Documentation](https://nipy.org/nibabel/dicom/siemens_csa.html)** - Original format specification
- **[DICOM Standard](https://www.dicomstandard.org/)** - Official DICOM specification
- **[pydicom Documentation](https://pydicom.github.io/)** - Working with DICOM in Python

---

**Last Updated:** 2025-10-29

**Format Versions Covered:** CSA1 (legacy), CSA2 (SV10)

**Based on:** NiBabel documentation and csa_header 1.0+ implementation
