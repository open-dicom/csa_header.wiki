# References and External Resources

> **Comprehensive collection of related documentation, tools, and academic resources**

---

## Table of Contents

- [Primary Documentation](#primary-documentation)
- [DICOM Specifications](#dicom-specifications)
- [Related Python Libraries](#related-python-libraries)
- [Neuroimaging Analysis Tools](#neuroimaging-analysis-tools)
- [Conversion and Utilities](#conversion-and-utilities)
- [Academic References](#academic-references)
- [Community Resources](#community-resources)

---

## Primary Documentation

### CSA Header Library

- **GitHub Repository**: [open-dicom/csa_header](https://github.com/open-dicom/csa_header)
  - Source code and development
  - Issue tracker for bugs and feature requests
  - Contributing guidelines
  - Example scripts and integration code

- **PyPI Package**: [pypi.org/project/csa_header](https://pypi.org/project/csa_header/)
  - Installation and version history
  - Package dependencies
  - Release notes

- **This Wiki**: Complete documentation suite
  - [[Quick Start]] - Getting started guide
  - [[User Guide]] - Practical examples
  - [[Technical Reference]] - Format specifications
  - [[Integration with NiBabel]] - Workflow examples
  - [[Troubleshooting]] - Common issues and solutions
  - [[Glossary]] - Terminology reference

### Original CSA Format Documentation

- **NiBabel CSA Documentation**: [nipy.org/nibabel/dicom/siemens_csa.html](https://nipy.org/nibabel/dicom/siemens_csa.html)
  - ⭐ **Essential reading** - Original technical specification
  - Comprehensive explanation of CSA1 and CSA2 binary formats
  - Historical context and evolution
  - Low-level parsing details
  - **Credit**: The `csa_header` library is based on NiBabel's excellent documentation and parsing approach

---

## DICOM Specifications

### Official Standards

- **DICOM Standard**: [dicomstandard.org](https://www.dicomstandard.org/)
  - Official DICOM specification (current edition)
  - Part 5: Data Structures and Encoding - [dicom.nema.org/medical/dicom/current/output/html/part05.html](https://dicom.nema.org/medical/dicom/current/output/html/part05.html)
  - Part 6: Data Dictionary - [dicom.nema.org/medical/dicom/current/output/html/part06.html](https://dicom.nema.org/medical/dicom/current/output/html/part06.html)
  - Private tags documentation: [Part 5, Section 7.8](https://dicom.nema.org/medical/dicom/current/output/html/part05.html#sect_7.8)

- **DICOM Standard Browser**: [dicom.innolitics.com](https://dicom.innolitics.com/)
  - Searchable DICOM tag reference
  - User-friendly interface
  - Tag definitions and value representations

### Siemens-Specific Documentation

- **Siemens DICOM Conformance Statements**
  - Available from Siemens for specific scanner models
  - Details on private tag usage (0029,xxxx range)
  - Scanner software version-specific information
  - **Note**: Typically requires Siemens customer access

---

## Related Python Libraries

### Essential Companions

#### pydicom

- **Homepage**: [pydicom.github.io](https://pydicom.github.io/)
- **GitHub**: [github.com/pydicom/pydicom](https://github.com/pydicom/pydicom)
- **Documentation**: [pydicom.github.io/pydicom/stable/](https://pydicom.github.io/pydicom/stable/)

**Purpose**: Read and write DICOM files in Python

**Key features:**
- Pure Python implementation
- Read/write DICOM datasets
- Access to all DICOM tags (standard and private)
- Image pixel data handling

**Used with csa_header:**
```python
import pydicom
from csa_header import CsaHeader

dcm = pydicom.dcmread('file.dcm')
csa = CsaHeader(dcm[0x0029, 0x1010].value).read()
```

#### NiBabel

- **Homepage**: [nipy.org/nibabel/](https://nipy.org/nibabel/)
- **GitHub**: [github.com/nipy/nibabel](https://github.com/nipy/nibabel)
- **Documentation**: [nipy.org/nibabel/](https://nipy.org/nibabel/)

**Purpose**: Access a cacophony of neuro-imaging file formats

**Key features:**
- Load/save NIfTI, DICOM, PAR/REC, and many other formats
- Affine transformations and coordinate systems
- Header manipulation
- Memory-mapped file support

**Used with csa_header:**
```python
import nibabel as nib
from csa_header import CsaHeader

nib_img = nib.load('scan.dcm')  # Image data
csa_info = CsaHeader(...).read()  # Metadata

# Combine for complete analysis
```

See: [[Integration with NiBabel]] for complete workflows

#### NumPy

- **Homepage**: [numpy.org](https://numpy.org/)
- **Documentation**: [numpy.org/doc/stable/](https://numpy.org/doc/stable/)

**Purpose**: Fundamental package for scientific computing

**Used with csa_header:**
```python
import numpy as np

# Work with extracted arrays
slice_times = np.array(csa_info['MosaicRefAcqTimes']['value'])
bvals = np.array(bvals_list)
bvecs = np.array(bvecs_list).T
```

### Additional Neuroimaging Libraries

#### DIPY (Diffusion Imaging in Python)

- **Homepage**: [dipy.org](https://dipy.org/)
- **Documentation**: [docs.dipy.org](https://docs.dipy.org/)

**Purpose**: Diffusion MRI analysis

**Integration with csa_header:**
```python
from dipy.io.gradients import read_bvals_bvecs

# Extract with csa_header, analyze with DIPY
bvals, bvecs = extract_bvecs_bvals(dicom_dir)  # csa_header
# ... then use DIPY for tensor fitting
```

#### SimpleITK

- **Homepage**: [simpleitk.org](https://simpleitk.org/)
- **Documentation**: [simpleitk.readthedocs.io](https://simpleitk.readthedocs.io/)

**Purpose**: Medical image analysis toolkit

**Integration**: Use for advanced image processing after extracting metadata with csa_header

---

## Neuroimaging Analysis Tools

These tools use CSA header information for preprocessing and analysis:

### fMRI Analysis Packages

#### SPM (Statistical Parametric Mapping)

- **Homepage**: [fil.ion.ucl.ac.uk/spm/](https://www.fil.ion.ucl.ac.uk/spm/)
- **Documentation**: [fil.ion.ucl.ac.uk/spm/doc/](https://www.fil.ion.ucl.ac.uk/spm/doc/)
- **Platform**: MATLAB

**Uses CSA for:**
- Slice timing correction (requires slice acquisition times)
- Realignment and preprocessing

**Integration**: Extract slice times with csa_header, use in SPM batch scripts

#### FSL (FMRIB Software Library)

- **Homepage**: [fsl.fmrib.ox.ac.uk/fsl/](https://fsl.fmrib.ox.ac.uk/fsl/)
- **Documentation**: [fsl.fmrib.ox.ac.uk/fsl/fslwiki](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki)
- **Platform**: Command-line (Linux/Mac)

**Uses CSA for:**
- Slice timing correction (`slicetimer`)
- FEAT preprocessing

**Integration**: Export slice times to text file, use with `slicetimer --tcustom`

#### AFNI (Analysis of Functional NeuroImages)

- **Homepage**: [afni.nimh.nih.gov](https://afni.nimh.nih.gov/)
- **Documentation**: [afni.nimh.nih.gov/pub/dist/doc/htmldoc/](https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/)
- **Platform**: Command-line (Linux/Mac)

**Uses CSA for:**
- Slice timing correction (`3dTshift`)

#### fMRIPrep

- **Homepage**: [fmriprep.org](https://fmriprep.org/)
- **Documentation**: [fmriprep.org/en/stable/](https://fmriprep.org/en/stable/)
- **Platform**: Docker/Singularity container

**Uses CSA for:**
- Automatic slice timing correction (reads from BIDS JSON)
- Requires CSA metadata in BIDS sidecar files

**Integration**: Use `dcm2niix` with JSON export, or extract with csa_header

### Diffusion Analysis Tools

#### MRtrix3

- **Homepage**: [mrtrix.org](https://www.mrtrix.org/)
- **Documentation**: [mrtrix.readthedocs.io](https://mrtrix.readthedocs.io/)

**Uses CSA for:**
- B-values and gradient directions
- DWI preprocessing and tensor fitting

**Integration**: Export bvals/bvecs in FSL format

#### DSI Studio

- **Homepage**: [dsi-studio.labsolver.org](http://dsi-studio.labsolver.org/)

**Uses CSA for:**
- Diffusion parameter extraction
- DTI and advanced diffusion models

---

## Conversion and Utilities

### DICOM to NIfTI Converters

#### dcm2niix

- **GitHub**: [github.com/rordenlab/dcm2niix](https://github.com/rordenlab/dcm2niix)
- **Documentation**: [nitrc.org/plugins/mwiki/index.php/dcm2nii:MainPage](https://www.nitrc.org/plugins/mwiki/index.php/dcm2nii:MainPage)

**⭐ Highly recommended** - Industry-standard converter

**Features:**
- Fast C++ implementation
- Comprehensive CSA header extraction
- Exports metadata to JSON sidecars (BIDS-compatible)
- Handles mosaic, multi-echo, and complex acquisitions

**Usage:**
```bash
# Convert with JSON sidecar (includes CSA metadata)
dcm2niix -b y -z y -o output/ input_dicoms/

# Outputs:
# - scan.nii.gz (NIfTI image)
# - scan.json (metadata including slice timing, etc.)
```

**Comparison with csa_header:**
- `dcm2niix`: All-in-one conversion + metadata extraction (C++)
- `csa_header`: Python library for programmatic CSA access and custom pipelines

#### dicom2nifti

- **GitHub**: [github.com/icometrix/dicom2nifti](https://github.com/icometrix/dicom2nifti)
- **PyPI**: [pypi.org/project/dicom2nifti/](https://pypi.org/project/dicom2nifti/)

**Purpose**: Pure Python DICOM to NIfTI converter

### BIDS Tools

#### PyBIDS

- **GitHub**: [github.com/bids-standard/pybids](https://github.com/bids-standard/pybids)
- **Documentation**: [bids-standard.github.io/pybids/](https://bids-standard.github.io/pybids/)

**Purpose**: Python tools for working with BIDS datasets

**Integration**: Create BIDS-compliant JSON sidecars using csa_header metadata

#### BIDS Validator

- **GitHub**: [github.com/bids-standard/bids-validator](https://github.com/bids-standard/bids-validator)
- **Web**: [bids-standard.github.io/bids-validator/](https://bids-standard.github.io/bids-validator/)

**Purpose**: Validate BIDS dataset structure

**Use**: Verify BIDS datasets created with csa_header metadata

### DICOM Utilities

#### DCMTK (DICOM Toolkit)

- **Homepage**: [dicom.offis.de/dcmtk](https://dicom.offis.de/dcmtk.php.en)
- **Documentation**: [support.dcmtk.org/docs/](https://support.dcmtk.org/docs/)

**Purpose**: C++ DICOM toolkit with command-line utilities

**Useful commands:**
- `dcmdump`: Display DICOM file contents (including private tags)
- `dcmconv`: Convert between transfer syntaxes

**Example:**
```bash
# Dump CSA Series Header Info
dcmdump +P 0029,1010 scan.dcm

# Useful for debugging CSA parsing issues
```

#### GDCM (Grassroots DICOM)

- **Homepage**: [gdcm.sourceforge.net](http://gdcm.sourceforge.net/)
- **GitHub**: [github.com/malaterre/GDCM](https://github.com/malaterre/GDCM)

**Purpose**: C++ DICOM library with CSA support

---

## Academic References

### CSA Headers and Siemens MRI

While there isn't a single canonical academic paper on CSA headers (they're part of Siemens' proprietary format), these resources are relevant:

1. **NiBabel Project**
   - Brett, M., Markiewicz, C. J., Hanke, M., et al. (2020). "nipy/nibabel". *Zenodo*.
   - DOI: [10.5281/zenodo.3583002](https://doi.org/10.5281/zenodo.3583002)
   - The foundational work for CSA parsing in Python

2. **DICOM Standard**
   - NEMA (National Electrical Manufacturers Association). "Digital Imaging and Communications in Medicine (DICOM) Standard"
   - Available: [dicomstandard.org](https://www.dicomstandard.org/)

3. **dcm2niix**
   - Li, X., Morgan, P. S., Ashburner, J., Smith, J., & Rorden, C. (2016). "The first step for neuroimaging data analysis: DICOM to NIfTI conversion." *Journal of Neuroscience Methods*, 264, 47-56.
   - DOI: [10.1016/j.jneumeth.2016.03.001](https://doi.org/10.1016/j.jneumeth.2016.03.001)

### Slice Timing Correction

4. Sladky, R., Friston, K. J., Tröstl, J., Cunnington, R., Moser, E., & Windischberger, C. (2011). "Slice-timing effects and their correction in functional MRI." *NeuroImage*, 58(2), 588-594.
   - DOI: [10.1016/j.neuroimage.2011.06.078](https://doi.org/10.1016/j.neuroimage.2011.06.078)

5. Henson, R. N., Büchel, C., Josephs, O., & Friston, K. (1999). "The slice-timing problem in event-related fMRI." *NeuroImage*, 9(6), 125.

### Diffusion MRI

6. Basser, P. J., Mattiello, J., & LeBihan, D. (1994). "MR diffusion tensor spectroscopy and imaging." *Biophysical Journal*, 66(1), 259-267.
   - DOI: [10.1016/S0006-3495(94)80775-1](https://doi.org/10.1016/S0006-3495(94)80775-1)

7. Jones, D. K., & Basser, P. J. (2004). ""Squashing peanuts and smashing pumpkins": How noise distorts diffusion-weighted MR data." *Magnetic Resonance in Medicine*, 52(5), 979-993.
   - DOI: [10.1002/mrm.20283](https://doi.org/10.1002/mrm.20283)

### BIDS Standard

8. Gorgolewski, K. J., Auer, T., Calhoun, V. D., et al. (2016). "The brain imaging data structure, a format for organizing and describing outputs of neuroimaging experiments." *Scientific Data*, 3, 160044.
   - DOI: [10.1038/sdata.2016.44](https://doi.org/10.1038/sdata.2016.44)

---

## Community Resources

### Forums and Discussion

- **Neurostars**: [neurostars.org](https://neurostars.org/)
  - Neuroimaging community forum
  - Questions about fMRI preprocessing, DICOM handling, etc.

- **NITRC (NeuroImaging Tools & Resources Collaboratory)**: [nitrc.org](https://www.nitrc.org/)
  - Resource sharing for neuroimaging community

### Standards and Specifications

- **BIDS Specification**: [bids-specification.readthedocs.io](https://bids-specification.readthedocs.io/)
  - Brain Imaging Data Structure standard
  - Defines JSON sidecar requirements

- **NIfTI Format**: [nifti.nimh.nih.gov](https://nifti.nimh.nih.gov/)
  - NIfTI-1 file format specification

### Training and Tutorials

- **NiBabel Tutorial**: [nipy.org/nibabel/gettingstarted.html](https://nipy.org/nibabel/gettingstarted.html)
  - Getting started with NiBabel

- **Andy's Brain Book**: [andysbrainbook.readthedocs.io](https://andysbrainbook.readthedocs.io/)
  - Comprehensive fMRI analysis tutorials

- **MRI Questions**: [mriquestions.com](https://mriquestions.com/)
  - Excellent resource for understanding MRI physics and parameters

---

## Citing This Library

If you use `csa_header` in your research, please cite:

**Software citation:**
```
csa_header: Parse CSA header information from Siemens MRI acquisitions
https://github.com/open-dicom/csa_header
```

**BibTeX:**
```bibtex
@software{csa_header,
  title = {csa_header: Parse CSA header information from Siemens MRI acquisitions},
  author = {{open-dicom contributors}},
  url = {https://github.com/open-dicom/csa_header},
  year = {2025},
  note = {Python package for parsing Siemens CSA headers}
}
```

**Please also cite NiBabel** as the original source of CSA parsing methodology:
```bibtex
@software{nibabel,
  author = {Brett, Matthew and Markiewicz, Christopher J. and Hanke, Michael and
            Côté, Marc-Alexandre and Cipollini, Ben and McCarthy, Paul and
            Jarecka, Dorota and Cheng, Christopher P. and Halchenko, Yaroslav O. and
            Cottaar, Michiel and Ghosh, Satrajit and Larson, Eric and Wassermann, Demian and
            Gerhard, Stephan and Lee, Gregory R. and Baratz, Zvi and Wang, Hao-Ting and
            Kastman, Erik and Rokem, Ariel and Burns, Christopher and others},
  title = {nipy/nibabel: 3.2.2},
  month = mar,
  year = 2021,
  publisher = {Zenodo},
  version = {3.2.2},
  doi = {10.5281/zenodo.4583002},
  url = {https://doi.org/10.5281/zenodo.4583002}
}
```

---

## See Also

- [[Home]] - Documentation home
- [[Quick Start]] - Getting started guide
- [[User Guide]] - Practical examples
- [[Technical Reference]] - Format specifications
- [[Glossary]] - Terminology reference

---

**Found a useful resource not listed here?** [Contribute to this page](https://github.com/open-dicom/csa_header/wiki/References/_edit)
