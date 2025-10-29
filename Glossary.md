# Glossary

> **Quick reference for terminology used in CSA header documentation**

This glossary provides definitions for technical terms, acronyms, and concepts used throughout the `csa_header` documentation.

---

## Table of Contents

- [CSA and DICOM Terms](#csa-and-dicom-terms)
- [MRI Acquisition Terms](#mri-acquisition-terms)
- [Data Format Terms](#data-format-terms)
- [Neuroimaging Analysis Terms](#neuroimaging-analysis-terms)
- [Programming Terms](#programming-terms)

---

## CSA and DICOM Terms

### ASCCONV
**ASCII Conversion** - A text-based format used by Siemens to encode complete scanner protocol parameters within CSA headers. Found in the `MrPhoenixProtocol` or `MrProtocol` tags. Uses Hungarian notation for parameter names.

**Example:**
```
### ASCCONV BEGIN ###
alTR[0] = 2000
alTE[0] = 30
### ASCCONV END ###
```

**See**: [[Technical Reference#ascconv-protocol-format]]

---

### CSA Header
**Common Siemens Architecture Header** - Proprietary binary data structures embedded in Siemens MRI DICOM files as private tags. Contains acquisition and protocol parameters not available in standard DICOM tags.

**Tags:** `(0029, 1010)` Series Header, `(0029, 1020)` Image Header

**See**: [[Technical Reference#what-are-csa-headers]]

---

### CSA1
Legacy CSA header format without format identifier. Distinguishing feature: 8-byte header, item length calculated as `xx[0] - offset`.

**Identifiers:** No magic number, first 4 bytes are tag count

**See**: [[Technical Reference#csa1-format-legacy]]

---

### CSA2
Modern CSA header format (2010+) with 'SV10' magic number identifier. Distinguishing feature: 16-byte header, item length stored directly in `xx[1]`.

**Identifier:** Begins with `'SV10'` (bytes: `0x53 0x56 0x31 0x30`)

**See**: [[Technical Reference#csa2-format-modern]]

---

### DICOM
**Digital Imaging and Communications in Medicine** - International standard for medical imaging data. Defines file format, network protocols, and data structures for medical images and related information.

**Website:** [dicomstandard.org](https://www.dicomstandard.org/)

---

### Private Tag
DICOM tags with odd group numbers (e.g., `0029`, `0019`) reserved for manufacturer-specific data. CSA headers are stored in Siemens private tags `(0029, xxxx)`.

**Example:** `(0029, 1010)` - CSA Series Header Info

**DICOM Standard:** [Part 5, Section 7.8](https://dicom.nema.org/medical/dicom/current/output/html/part05.html#sect_7.8)

---

### Value Multiplicity (VM)
Number of values for a DICOM or CSA tag. VM=1 means single value, VM=3 means three values (e.g., gradient direction [x, y, z]).

**Example:**
- `NumberOfPrescans`: VM=1, single integer
- `GradientDelayTime`: VM=3, three floats [36.0, 35.0, 31.0]

---

### Value Representation (VR)
DICOM data type code indicating how to interpret tag values.

**Common VR codes:**
- `IS` - Integer String ("42" → int)
- `DS` - Decimal String ("3.14" → float)
- `FD` - Floating Point Double (64-bit float)
- `UL` - Unsigned Long (32-bit unsigned int)

**See**: [[Technical Reference#csa1-format-legacy]] (VR codes table)

---

## MRI Acquisition Terms

### B-value
**Diffusion weighting factor** - Quantifies the strength and timing of diffusion-encoding gradients in DWI/DTI sequences. Measured in s/mm². Common values: 0 (no diffusion weighting), 1000, 2000, 3000.

**Location:** CSA Image Header `(0029, 1020)`, tag `B_value`

**Example:** `b_value = 1000` s/mm²

**See**: [[User Guide#diffusion-mri-dwidti]]

---

### B0 Image
Reference diffusion image acquired with no diffusion weighting (b-value = 0). Used as baseline for DTI analysis.

**Characteristics:**
- B-value: 0
- Gradient direction: [0, 0, 0]
- Higher SNR than diffusion-weighted images

---

### Diffusion Gradient Direction
Unit vector specifying the direction of diffusion-encoding gradients in DWI/DTI. Typically normalized to magnitude 1.0.

**Location:** CSA Image Header, tag `DiffusionGradientDirection`

**Example:** `[0.707, 0.707, 0.0]` - Gradient along diagonal in xy-plane

**See**: [[User Guide#diffusion-mri-dwidti]]

---

### DTI
**Diffusion Tensor Imaging** - MRI technique that measures water diffusion in brain tissue to infer white matter structure. Requires b-values and gradient directions from CSA headers.

**Related terms:** DWI, diffusion-weighted imaging, tractography

---

### EPI
**Echo Planar Imaging** - Fast MRI acquisition technique commonly used for fMRI and DWI. Acquires slices sequentially, making slice timing information critical for fMRI analysis.

**Characteristics:**
- Sequential slice acquisition
- Slice timing recorded in CSA headers
- Susceptible to distortions

---

### Flip Angle
Angle (in degrees) through which the net magnetization is rotated by an RF pulse. Common values: 90° (saturation), small angles for gradient echo (e.g., 12°, 20°).

**Location:** ASCCONV protocol, `adFlipAngleDegree[0]`

**Example:** `flip_angle = 90.0` degrees

---

### FOV
**Field of View** - Physical extent of the imaged region in mm. Can be different in phase and readout directions.

**Location:** ASCCONV protocol
- `sSliceArray.asSlice[n].dPhaseFOV` - Phase FOV (mm)
- `sSliceArray.asSlice[n].dReadoutFOV` - Readout FOV (mm)

**Example:** `FOV = 230.0 mm × 230.0 mm`

---

### Mosaic
Siemens-specific image format where multiple 2D slices are arranged in a 2D grid (mosaic) and stored as a single DICOM image. Requires CSA header information to reconstruct individual slices.

**CSA tag:** `NumberOfImagesInMosaic` - Number of slices in the mosaic

**See**: [[Technical Reference#header-hierarchy]]

---

### Phase Encoding Direction
Direction of phase encoding gradient in k-space acquisition. Important for distortion correction in EPI.

**Location:** CSA Series Header, `PhaseEncodingDirectionPositive`

**Values:**
- Positive (1): Anterior → Posterior or Left → Right
- Negative (0): Posterior → Anterior or Right → Left

**BIDS notation:** `"j"` (positive), `"j-"` (negative), `"i"`, `"i-"`

---

### Slice Timing
Acquisition time for each slice relative to the start of the TR (volume acquisition). Essential for slice timing correction in fMRI preprocessing.

**Location:** CSA Series Header, tag `MosaicRefAcqTimes`

**Units:** Milliseconds (ms)

**Example:** `[0.0, 52.5, 105.0, 157.5, ...]` for interleaved acquisition

**See**: [[User Guide#functional-mri-fmri]]

---

### TE
**Echo Time** - Time between RF excitation and echo acquisition. Measured in milliseconds.

**Location:** ASCCONV protocol, `alTE[0]`

**Typical values:**
- T1-weighted: 10-30 ms
- T2-weighted: 80-120 ms
- fMRI (BOLD): 25-40 ms

**See**: [[User Guide#functional-mri-fmri]]

---

### TI
**Inversion Time** - Time between inversion pulse and acquisition in inversion recovery sequences. Measured in milliseconds.

**Location:** ASCCONV protocol, `alTI[0]`

**Example:** MPRAGE with TI = 900 ms

---

### TR
**Repetition Time** - Time between successive RF excitations of the same slice. Measured in milliseconds.

**Location:** ASCCONV protocol, `alTR[0]`

**Typical values:**
- fMRI: 1500-3000 ms
- Structural T1: 2000-2500 ms
- Fast gradient echo: 5-20 ms

**See**: [[User Guide#functional-mri-fmri]]

---

## Data Format Terms

### Affine Transformation
4×4 matrix that maps voxel coordinates (i, j, k) to world coordinates (x, y, z) in mm. Stored in NIfTI header, derived from DICOM orientation information.

**Example:**
```
[[  -3.    0.    0.  117. ]
 [   0.    3.    0. -117. ]
 [   0.    0.    3.  -72. ]
 [   0.    0.    0.    1. ]]
```

**Used by:** NiBabel for spatial transformations

---

### BIDS
**Brain Imaging Data Structure** - Standard for organizing and describing neuroimaging data. Defines directory structure and JSON sidecar files containing metadata (often extracted from CSA headers).

**Website:** [bids-specification.readthedocs.io](https://bids-specification.readthedocs.io/)

**See**: [[Integration with NiBabel#bids-conversion-workflow]]

---

### Binary Format
Data encoded as raw bytes rather than human-readable text. CSA headers use little-endian binary format with 4-byte alignment.

**Properties:**
- Compact storage
- Fast parsing
- Requires format specification to decode

---

### Endianness
Byte order for multi-byte values. CSA headers always use **little-endian** (least significant byte first), regardless of platform.

**Example:**
- Value: 0x12345678
- Little-endian bytes: `78 56 34 12`
- Big-endian bytes: `12 34 56 78`

**See**: [[Technical Reference#general-properties]]

---

### Hungarian Notation
Variable naming convention using prefixes to indicate type. Used extensively in ASCCONV protocol parameters.

**Prefixes:**
- `l` - Long integer (lRepetitions)
- `d` - Double (dReadoutFOV)
- `s` - Structure (sDiffusion)
- `a` - Array (alTR)
- `b` - Boolean (bEddyCurrentComp)

**See**: [[Technical Reference#hungarian-notation]]

---

### JSON Sidecar
JSON file accompanying a NIfTI file, containing metadata. Used in BIDS datasets. Often populated with CSA header information.

**Example:**
```json
{
  "RepetitionTime": 2.0,
  "EchoTime": 0.03,
  "SliceTiming": [0.0, 0.0525, 0.105, ...]
}
```

**See**: [[Integration with NiBabel#bids-conversion-workflow]]

---

### NIfTI
**Neuroimaging Informatics Technology Initiative** - Standard file format for neuroimaging data. Extension: `.nii` or `.nii.gz` (compressed).

**Properties:**
- Single file format (unlike DICOM)
- Includes affine transformation
- Commonly used in neuroimaging analysis

**Website:** [nifti.nimh.nih.gov](https://nifti.nimh.nih.gov/)

---

### Null-Terminated String
String encoded as sequence of bytes ending with null byte (0x00). Used extensively in CSA binary format for tag names.

**Example:**
```
"NumberOfPrescans\x00"  # C-style string
```

---

## Neuroimaging Analysis Terms

### fMRI
**Functional Magnetic Resonance Imaging** - MRI technique measuring brain activity via blood oxygenation (BOLD signal). Requires slice timing correction using CSA-extracted timing information.

**CSA parameters needed:**
- Slice timing (`MosaicRefAcqTimes`)
- TR (`alTR[0]`)
- TE (`alTE[0]`)

**See**: [[User Guide#functional-mri-fmri]]

---

### Quality Assurance (QA)
Process of verifying acquisition parameters match expected protocol. CSA headers enable comprehensive QA by providing complete acquisition details.

**Use cases:**
- Protocol verification
- Scan quality metrics
- Consistency checking across sessions

**See**: [[User Guide#protocol-verification-and-qa]]

---

### Slice Timing Correction
Preprocessing step that adjusts fMRI time series for different slice acquisition times within each TR. Requires accurate slice timing from CSA headers.

**Tools:** SPM, FSL (slicetimer), AFNI (3dTshift), fMRIPrep

**See**: [[User Guide#functional-mri-fmri]]

---

### Tensor Fitting
Process of estimating diffusion tensor from DWI data. Requires b-values and gradient directions extracted from CSA headers.

**Tools:** FSL (dtifit), MRtrix, DIPY

**See**: [[User Guide#diffusion-mri-dwidti]]

---

## Programming Terms

### Dictionary
Python data structure storing key-value pairs. CSA headers are parsed into nested dictionaries.

**Example:**
```python
{
    'B_value': {'index': 1, 'VR': 'IS', 'VM': 1, 'value': 1000},
    'MrPhoenixProtocol': {'value': {'alTR': [2000], ...}}
}
```

---

### Type Hints
Python syntax for annotating expected types of variables and function parameters. Used throughout `csa_header` for clarity.

**Example:**
```python
def extract_csa(dicom_path: str) -> dict:
    """Extract CSA header information."""
    ...
```

---

### Unpacker
Class that reads binary data using struct format strings. `csa_header` uses an `Unpacker` class to efficiently parse CSA binary format.

**Format strings:**
- `'I'` - Unsigned int (4 bytes)
- `'64s'` - String (64 bytes)
- `'<'` - Little-endian

**See**: [[Technical Reference#unpacker-implementation]]

---

## Common Abbreviations

| Abbreviation | Full Term | Category |
|--------------|-----------|----------|
| AFNI | Analysis of Functional NeuroImages | Analysis tool |
| ASCCONV | ASCII Conversion | CSA format |
| BIDS | Brain Imaging Data Structure | Data standard |
| BOLD | Blood Oxygen Level Dependent | fMRI signal |
| CSA | Common Siemens Architecture | Siemens format |
| DICOM | Digital Imaging and Communications in Medicine | Standard |
| DS | Decimal String | VR code |
| DTI | Diffusion Tensor Imaging | MRI technique |
| DWI | Diffusion Weighted Imaging | MRI technique |
| EPI | Echo Planar Imaging | MRI technique |
| FOV | Field of View | Acquisition parameter |
| FSL | FMRIB Software Library | Analysis tool |
| IS | Integer String | VR code |
| NIfTI | Neuroimaging Informatics Technology Initiative | File format |
| QA | Quality Assurance | Process |
| RF | Radio Frequency | MRI physics |
| SNR | Signal-to-Noise Ratio | Image quality |
| SPM | Statistical Parametric Mapping | Analysis tool |
| TE | Echo Time | Timing parameter |
| TI | Inversion Time | Timing parameter |
| TR | Repetition Time | Timing parameter |
| VM | Value Multiplicity | DICOM property |
| VR | Value Representation | DICOM property |

---

## See Also

- [[Home]] - Documentation home
- [[Quick Start]] - Getting started guide
- [[Technical Reference]] - Detailed format specifications
- [[References]] - External resources and links

---

**Missing a term?** [Suggest an addition](https://github.com/open-dicom/csa_header/issues/new?title=Glossary:%20Add%20term)
