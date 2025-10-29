# User Guide: Practical CSA Header Usage

> **Audience:** Researchers and developers
>
> **Difficulty:** Beginner to Intermediate
>
> **Estimated reading time:** 20 minutes

This guide provides practical examples for common CSA header use cases in neuroimaging research.

---

## Table of Contents

- [Basic Usage](#basic-usage)
- [Functional MRI (fMRI)](#functional-mri-fmri)
- [Diffusion MRI (DWI/DTI)](#diffusion-mri-dwidti)
- [Protocol Verification and QA](#protocol-verification-and-qa)
- [Batch Processing](#batch-processing)
- [See Also](#see-also)

---

## Basic Usage

### Reading CSA Headers with pydicom

The standard workflow for extracting CSA information:

```python
import pydicom
from csa_header import CsaHeader

# Step 1: Load DICOM file
dcm = pydicom.dcmread('/path/to/siemens_dicom.dcm')

# Step 2: Extract CSA Series Header Info (0x0029, 0x1010)
if (0x0029, 0x1010) in dcm:
    series_header_bytes = dcm[0x0029, 0x1010].value
    series_info = CsaHeader(series_header_bytes).read()
    print(f"Series header contains {len(series_info)} tags")

# Step 3: Extract CSA Image Header Info (0x0029, 0x1020)
if (0x0029, 0x1020) in dcm:
    image_header_bytes = dcm[0x0029, 0x1020].value
    image_info = CsaHeader(image_header_bytes).read()
    print(f"Image header contains {len(image_info)} tags")
```

### Accessing Parsed Data

Each CSA tag returns a dictionary with metadata:

```python
series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()

# Access a specific parameter
prescans = series_info['NumberOfPrescans']
print(prescans)
# Output:
# {
#     'index': 1,
#     'VR': 'IS',           # Value Representation
#     'VM': 1,              # Value Multiplicity
#     'value': 0            # Actual value (type-converted)
# }

# Access just the value
n_prescans = series_info['NumberOfPrescans']['value']
print(f"Number of prescans: {n_prescans}")

# Access array values
gradient_delays = series_info['GradientDelayTime']['value']
print(f"Gradient delays: {gradient_delays}")
# Output: [36.0, 35.0, 31.0]
```

### Error Handling

Always handle potential errors when parsing CSA headers:

```python
from csa_header import CsaHeader, CsaReadError
import pydicom

def safe_csa_read(dicom_path: str) -> dict:
    """Safely read CSA headers with error handling."""
    try:
        dcm = pydicom.dcmread(dicom_path)

        # Check manufacturer
        if not hasattr(dcm, 'Manufacturer'):
            raise ValueError("No manufacturer information")

        if 'SIEMENS' not in dcm.Manufacturer.upper():
            raise ValueError(f"Not a Siemens file: {dcm.Manufacturer}")

        # Try to read CSA headers
        results = {}

        if (0x0029, 0x1010) in dcm:
            try:
                series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()
                results['series'] = series_info
            except CsaReadError as e:
                print(f"Warning: Could not parse series header: {e}")

        if (0x0029, 0x1020) in dcm:
            try:
                image_info = CsaHeader(dcm[0x0029, 0x1020].value).read()
                results['image'] = image_info
            except CsaReadError as e:
                print(f"Warning: Could not parse image header: {e}")

        return results

    except Exception as e:
        print(f"Error reading {dicom_path}: {e}")
        return {}
```

---

## Functional MRI (fMRI)

### Use Case: Slice Timing Extraction

Slice timing correction is a critical preprocessing step for fMRI. CSA headers contain the precise acquisition time for each slice.

> [!IMPORTANT]
> **Why slice timing matters:**
> - EPI sequences acquire slices sequentially, not simultaneously
> - Temporal misalignment can reduce statistical power
> - Essential for accurate hemodynamic response modeling
>
> **Tools that need this:** SPM, FSL, AFNI, fMRIPrep

```mermaid
flowchart LR
    A[fMRI DICOM] --> B[CSA Series Header<br/>0x0029,0x1010]
    B --> C[MosaicRefAcqTimes]
    C --> D[Slice Times Array]

    D --> E[SPM]
    D --> F[FSL slicetimer]
    D --> G[AFNI 3dTshift]

    style A fill:#e1f5ff
    style C fill:#fff4e1
    style D fill:#e8f5e9
```

#### Complete Slice Timing Extraction

```python
import pydicom
from csa_header import CsaHeader
from typing import Optional, Dict, List


def extract_slice_timing(dicom_path: str) -> Optional[Dict]:
    """
    Extract slice timing for fMRI preprocessing.

    Parameters
    ----------
    dicom_path : str
        Path to Siemens fMRI DICOM file

    Returns
    -------
    dict or None
        Dictionary with 'slice_times', 'n_slices', 'acquisition_order'
        Returns None if slice timing not available

    Examples
    --------
    >>> timing = extract_slice_timing('fmri_001.dcm')
    >>> print(timing['slice_times'][:5])
    [0.0, 52.5, 105.0, 157.5, 210.0]
    >>> print(timing['acquisition_order'])
    'interleaved'
    """
    dcm = pydicom.dcmread(dicom_path)

    if (0x0029, 0x1010) not in dcm:
        return None

    series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()

    # Get slice acquisition times
    if 'MosaicRefAcqTimes' not in series_info:
        return None

    slice_times = series_info['MosaicRefAcqTimes']['value']
    n_slices = series_info.get('NumberOfImagesInMosaic', {}).get('value', len(slice_times))

    # Determine acquisition order
    if slice_times == sorted(slice_times):
        acq_order = 'ascending'
    elif slice_times == sorted(slice_times, reverse=True):
        acq_order = 'descending'
    else:
        acq_order = 'interleaved'

    return {
        'slice_times': slice_times,
        'n_slices': n_slices,
        'acquisition_order': acq_order,
        'TR': None  # Can be added from protocol
    }


# Usage
timing_info = extract_slice_timing('fmri_scan.dcm')

if timing_info:
    print(f"Slice times (ms): {timing_info['slice_times']}")
    print(f"Number of slices: {timing_info['n_slices']}")
    print(f"Acquisition order: {timing_info['acquisition_order']}")
else:
    print("⚠️  Slice timing not available for this sequence")
```

**Expected output:**
```
Slice times (ms): [0.0, 52.5, 105.0, 157.5, 210.0, ...]
Number of slices: 36
Acquisition order: interleaved
```

#### Using Slice Timing with SPM

```matlab
% In SPM batch editor (matlabbatch)
% After extracting slice_times with Python

matlabbatch{1}.spm.temporal.st.scans = {sessions};
matlabbatch{1}.spm.temporal.st.nslices = 36;
matlabbatch{1}.spm.temporal.st.tr = 2.0;  % seconds
matlabbatch{1}.spm.temporal.st.ta = 2.0 - (2.0/36);
matlabbatch{1}.spm.temporal.st.so = [0.0, 52.5, 105.0, ...];  % from Python
matlabbatch{1}.spm.temporal.st.refslice = 0;
```

#### Using Slice Timing with FSL

```bash
# Extract timing to file
python -c "
from extract_csa import extract_slice_timing
import numpy as np

timing = extract_slice_timing('fmri_001.dcm')
# Convert ms to seconds, normalize to TR
slice_times_sec = np.array(timing['slice_times']) / 1000.0
np.savetxt('slice_times.txt', slice_times_sec)
"

# Use with FSL slicetimer
slicetimer -i fmri_data.nii.gz \
           -o fmri_data_stc.nii.gz \
           --tcustom=slice_times.txt
```

### Use Case: TR/TE/Flip Angle Extraction

Extract timing parameters from the ASCCONV protocol:

```python
def extract_fmri_parameters(dicom_path: str) -> Dict:
    """
    Extract fMRI acquisition parameters from CSA headers.

    Parameters
    ----------
    dicom_path : str
        Path to Siemens fMRI DICOM file

    Returns
    -------
    dict
        Dictionary containing TR, TE, flip angle, and other parameters
    """
    dcm = pydicom.dcmread(dicom_path)

    if (0x0029, 0x1010) not in dcm:
        return {}

    series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()

    params = {}

    # Extract protocol parameters
    protocol = series_info.get('MrPhoenixProtocol', {}).get('value', {})

    if isinstance(protocol, dict):
        # TR (Repetition Time) in ms
        if 'alTR' in protocol and len(protocol['alTR']) > 0:
            params['TR_ms'] = protocol['alTR'][0]

        # TE (Echo Time) in ms
        if 'alTE' in protocol and len(protocol['alTE']) > 0:
            params['TE_ms'] = protocol['alTE'][0]

        # Flip angle in degrees
        if 'adFlipAngleDegree' in protocol and len(protocol['adFlipAngleDegree']) > 0:
            params['flip_angle'] = protocol['adFlipAngleDegree'][0]

        # Bandwidth (Hz/pixel)
        if 'sRXSPEC' in protocol and 'alDwellTime' in protocol['sRXSPEC']:
            dwell_time = protocol['sRXSPEC']['alDwellTime'][0]  # nanoseconds
            if dwell_time > 0:
                params['bandwidth_hz_px'] = 1e9 / (dwell_time * 2)

    # Slice timing
    if 'MosaicRefAcqTimes' in series_info:
        params['slice_times'] = series_info['MosaicRefAcqTimes']['value']

    # Number of slices
    if 'NumberOfImagesInMosaic' in series_info:
        params['n_slices'] = series_info['NumberOfImagesInMosaic']['value']

    # Phase encoding direction
    if 'PhaseEncodingDirectionPositive' in series_info:
        params['phase_encoding_positive'] = series_info['PhaseEncodingDirectionPositive']['value']

    return params


# Usage
params = extract_fmri_parameters('fmri_scan.dcm')

print(f"TR: {params.get('TR_ms')} ms ({params.get('TR_ms', 0) / 1000:.2f} s)")
print(f"TE: {params.get('TE_ms')} ms")
print(f"Flip angle: {params.get('flip_angle')}°")
print(f"Number of slices: {params.get('n_slices')}")
print(f"Bandwidth: {params.get('bandwidth_hz_px', 0):.1f} Hz/pixel")
```

**Expected output:**
```
TR: 2000 ms (2.00 s)
TE: 30 ms
Flip angle: 90.0°
Number of slices: 36
Bandwidth: 2232.1 Hz/pixel
```

---

## Diffusion MRI (DWI/DTI)

### Use Case: B-values and Gradient Directions

For diffusion tensor imaging (DTI) or diffusion-weighted imaging (DWI), extract b-values and gradient directions for each volume:

```mermaid
flowchart LR
    A[DWI DICOM] --> B[CSA Image Header<br/>0x0029,0x1020]
    B --> C[B_value]
    B --> D[DiffusionGradientDirection]

    C --> E[B-values List]
    D --> F[Gradient Table]

    E --> G[DTI Analysis]
    F --> G

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style E fill:#e8f5e9
    style F fill:#e8f5e9
```

> [!NOTE]
> B-values and gradients are stored in the **Image Header** (0x0029, 0x1020), not the Series Header. You need to extract them from each volume/slice.

#### Complete DWI Parameter Extraction

```python
import pydicom
import numpy as np
from csa_header import CsaHeader
from pathlib import Path
from typing import Dict, List


def extract_dwi_parameters(dicom_path: str) -> Dict:
    """
    Extract DWI parameters (b-value and gradient) from a single image.

    Parameters
    ----------
    dicom_path : str
        Path to Siemens DWI DICOM file

    Returns
    -------
    dict
        Dictionary with 'b_value' and 'gradient_direction'
    """
    dcm = pydicom.dcmread(dicom_path)
    dwi_params = {}

    # Get b-value and gradient from image header
    if (0x0029, 0x1020) in dcm:
        image_info = CsaHeader(dcm[0x0029, 0x1020].value).read()

        # B-value (s/mm²)
        if 'B_value' in image_info:
            dwi_params['b_value'] = image_info['B_value']['value']

        # Gradient direction (unit vector)
        if 'DiffusionGradientDirection' in image_info:
            dwi_params['gradient'] = image_info['DiffusionGradientDirection']['value']

    # Get diffusion scheme from series header
    if (0x0029, 0x1010) in dcm:
        series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()
        protocol = series_info.get('MrPhoenixProtocol', {}).get('value', {})

        if isinstance(protocol, dict) and 'sDiffusion' in protocol:
            dwi_params['n_directions'] = protocol['sDiffusion'].get('lDiffDirections')
            dwi_params['n_bvalues'] = protocol['sDiffusion'].get('lDiffWeightings')

            # Extract all b-values from protocol
            if 'alBValue' in protocol['sDiffusion']:
                dwi_params['bvalues_protocol'] = protocol['sDiffusion']['alBValue']

    return dwi_params


def extract_bvecs_bvals(dicom_directory: Path) -> tuple:
    """
    Extract b-values and gradient directions for all volumes in a directory.

    This generates bvals and bvecs files compatible with FSL/MRtrix.

    Parameters
    ----------
    dicom_directory : Path
        Directory containing DWI DICOM files

    Returns
    -------
    tuple of (bvals, bvecs)
        bvals: 1D array of b-values
        bvecs: 3xN array of gradient directions
    """
    dicom_files = sorted(dicom_directory.glob('*.dcm'))

    bvals = []
    bvecs = []

    for dcm_file in dicom_files:
        params = extract_dwi_parameters(str(dcm_file))

        b_value = params.get('b_value', 0)
        gradient = params.get('gradient', [0, 0, 0])

        bvals.append(b_value)
        bvecs.append(gradient)

    return np.array(bvals), np.array(bvecs).T  # 3xN format


# Usage: Single file
params = extract_dwi_parameters('dwi_b1000_001.dcm')
print(f"B-value: {params['b_value']} s/mm²")
print(f"Gradient direction: {params['gradient']}")

# Usage: Whole directory
from pathlib import Path

bvals, bvecs = extract_bvecs_bvals(Path('/path/to/dwi_dicom'))

# Save in FSL format
np.savetxt('bvals.txt', bvals[np.newaxis, :], fmt='%d')
np.savetxt('bvecs.txt', bvecs, fmt='%.6f')

print(f"Extracted {len(bvals)} volumes")
print(f"B-values: {np.unique(bvals)}")
```

**Expected output:**
```
B-value: 1000 s/mm²
Gradient direction: [0.707, 0.707, 0.0]

Extracted 65 volumes
B-values: [   0  1000]
```

#### Verifying Gradient Normalization

```python
def verify_gradient_normalization(gradient: List[float]) -> Dict:
    """Verify that gradient direction is properly normalized."""
    gradient = np.array(gradient)
    magnitude = np.linalg.norm(gradient)

    return {
        'gradient': gradient.tolist(),
        'magnitude': magnitude,
        'normalized': np.isclose(magnitude, 0.0) or np.isclose(magnitude, 1.0),
        'is_b0': np.isclose(magnitude, 0.0)
    }


# Check gradient
params = extract_dwi_parameters('dwi_file.dcm')
check = verify_gradient_normalization(params['gradient'])

if check['is_b0']:
    print("✓ B0 volume (no diffusion weighting)")
elif check['normalized']:
    print(f"✓ Gradient normalized: {check['gradient']}")
else:
    print(f"⚠️  Gradient not normalized: magnitude = {check['magnitude']}")
```

---

## Protocol Verification and QA

### Use Case: Verify Scan Matches Expected Protocol

Quality assurance by verifying that scans match expected acquisition parameters:

```python
from typing import Optional
import pydicom
from csa_header import CsaHeader


class ProtocolVerifier:
    """Verify that DICOM scans match expected protocol parameters."""

    def __init__(self, expected_protocol: Dict):
        """
        Initialize verifier with expected parameters.

        Parameters
        ----------
        expected_protocol : dict
            Dictionary of expected parameters, e.g.:
            {
                'TR': 2000,  # ms
                'TE': 30,    # ms
                'flip_angle': 90,  # degrees
                'n_slices': 36,
                'b_values': [0, 1000]
            }
        """
        self.expected = expected_protocol
        self.tolerance = {
            'TR': 1,  # ms
            'TE': 1,  # ms
            'flip_angle': 0.5,  # degrees
            'b_value': 10  # s/mm²
        }

    def verify(self, dicom_path: str) -> Dict:
        """
        Verify DICOM matches expected protocol.

        Returns
        -------
        dict
            Verification results with 'passed', 'mismatches', 'actual'
        """
        dcm = pydicom.dcmread(dicom_path)

        actual = {}
        mismatches = []

        # Extract actual parameters
        if (0x0029, 0x1010) in dcm:
            series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()
            protocol = series_info.get('MrPhoenixProtocol', {}).get('value', {})

            if isinstance(protocol, dict):
                actual['TR'] = protocol.get('alTR', [None])[0]
                actual['TE'] = protocol.get('alTE', [None])[0]
                actual['flip_angle'] = protocol.get('adFlipAngleDegree', [None])[0]

            if 'NumberOfImagesInMosaic' in series_info:
                actual['n_slices'] = series_info['NumberOfImagesInMosaic']['value']

        if (0x0029, 0x1020) in dcm:
            image_info = CsaHeader(dcm[0x0029, 0x1020].value).read()
            if 'B_value' in image_info:
                actual['b_value'] = image_info['B_value']['value']

        # Compare with expected
        for param, expected_val in self.expected.items():
            actual_val = actual.get(param)

            if actual_val is None:
                mismatches.append({
                    'parameter': param,
                    'expected': expected_val,
                    'actual': None,
                    'status': 'missing'
                })
                continue

            # Check with tolerance
            if param in self.tolerance:
                tol = self.tolerance[param]
                if abs(actual_val - expected_val) > tol:
                    mismatches.append({
                        'parameter': param,
                        'expected': expected_val,
                        'actual': actual_val,
                        'difference': abs(actual_val - expected_val),
                        'status': 'mismatch'
                    })
            else:
                if actual_val != expected_val:
                    mismatches.append({
                        'parameter': param,
                        'expected': expected_val,
                        'actual': actual_val,
                        'status': 'mismatch'
                    })

        return {
            'passed': len(mismatches) == 0,
            'mismatches': mismatches,
            'actual': actual
        }


# Usage for QA pipeline
expected = {
    'TR': 2000,       # ms
    'TE': 30,         # ms
    'flip_angle': 90,  # degrees
    'n_slices': 36
}

verifier = ProtocolVerifier(expected)
result = verifier.verify('scan_001.dcm')

if result['passed']:
    print("✓ Protocol verified - all parameters match")
else:
    print("✗ Protocol mismatch detected:")
    for mismatch in result['mismatches']:
        param = mismatch['parameter']
        expected_val = mismatch['expected']
        actual_val = mismatch['actual']
        print(f"  {param}: expected {expected_val}, got {actual_val}")
```

**Example output (mismatch):**
```
✗ Protocol mismatch detected:
  TR: expected 2000, got 2500
  TE: expected 30, got 35
```

**Example output (match):**
```
✓ Protocol verified - all parameters match
```

---

## Batch Processing

### Process Multiple Files

Extract CSA information from multiple DICOM files:

```python
from pathlib import Path
from typing import List, Dict
import pandas as pd


def batch_extract_csa(
    dicom_files: List[Path],
    output_csv: Optional[Path] = None
) -> pd.DataFrame:
    """
    Extract CSA information from multiple DICOM files.

    Parameters
    ----------
    dicom_files : list of Path
        List of DICOM file paths
    output_csv : Path, optional
        If provided, save results to CSV

    Returns
    -------
    DataFrame
        DataFrame containing extracted parameters
    """
    results = []

    for dcm_file in dicom_files:
        try:
            dcm = pydicom.dcmread(dcm_file)

            row = {
                'filename': dcm_file.name,
                'series_description': getattr(dcm, 'SeriesDescription', 'N/A'),
                'series_number': getattr(dcm, 'SeriesNumber', None)
            }

            # Extract from series header
            if (0x0029, 0x1010) in dcm:
                series_info = CsaHeader(dcm[0x0029, 0x1010].value).read()
                protocol = series_info.get('MrPhoenixProtocol', {}).get('value', {})

                if isinstance(protocol, dict):
                    row['TR'] = protocol.get('alTR', [None])[0]
                    row['TE'] = protocol.get('alTE', [None])[0]
                    row['flip_angle'] = protocol.get('adFlipAngleDegree', [None])[0]

            # Extract from image header
            if (0x0029, 0x1020) in dcm:
                image_info = CsaHeader(dcm[0x0029, 0x1020].value).read()
                row['b_value'] = image_info.get('B_value', {}).get('value')

                gradient = image_info.get('DiffusionGradientDirection', {}).get('value', [])
                if gradient:
                    row['gradient_x'] = gradient[0]
                    row['gradient_y'] = gradient[1]
                    row['gradient_z'] = gradient[2]

            results.append(row)

        except Exception as e:
            print(f"Error processing {dcm_file}: {e}")

    df = pd.DataFrame(results)

    if output_csv:
        df.to_csv(output_csv, index=False)
        print(f"Saved results to {output_csv}")

    return df


# Usage
dicom_files = list(Path('/path/to/dicoms').glob('*.dcm'))
df = batch_extract_csa(dicom_files, output_csv='csa_summary.csv')

print(df.head())
print(f"\nProcessed {len(df)} files")
print(f"Unique b-values: {df['b_value'].unique()}")
```

---

## See Also

### Getting Started
- **[[Quick Start]]** - 5-minute tutorial for beginners
- **[[Integration with NiBabel]]** - Combine with neuroimaging workflows

### Technical Reference
- **[[Technical Reference]]** - CSA format specifications
- **[[Glossary]]** - Definitions of technical terms

### Help
- **[[Troubleshooting]]** - Common issues and solutions
- **[GitHub Issues](https://github.com/open-dicom/csa_header/issues)** - Report bugs

---

**Ready for more advanced workflows?** See [[Integration with NiBabel]] for complete pipeline examples.
