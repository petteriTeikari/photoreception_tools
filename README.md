# photoreception_tools

> MATLAB utility functions for photopigment nomogram creation and ocular media filtering.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'secondaryColor': '#FDF2E9', 'secondaryBorderColor': '#D4A574', 'secondaryTextColor': '#2C3E50', 'tertiaryColor': '#EAFAF1', 'tertiaryBorderColor': '#82C9A1', 'tertiaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'mainBkg': '#E8F4FD', 'nodeBorder': '#7BA7C9', 'clusterBkg': '#F8F9FA', 'clusterBorder': '#BDC3C7', 'fontSize': '14px'}}}%%
graph LR
    A[Wavelength Range]:::input --> B[Nomogram Generator]
    B --> C[Photopigment Template]
    D[Lens / Media Model]:::input --> E[Filtered Spectrum]:::output
    C --> E

    classDef input fill:#FDF2E9,stroke:#D4A574
    classDef output fill:#EAFAF1,stroke:#82C9A1
```

## Overview

photoreception_tools provides foundational MATLAB utilities for computational photoreception research. The library generates photopigment absorbance templates (nomograms) from published template equations and applies age-dependent ocular media filtering to convert between corneal and retinal spectral quantities.

These functions serve as building blocks for higher-level analyses such as silent substitution design, spectral sensitivity fitting, and effective irradiance computation. The library is used as a submodule by several related repositories.

## Key Features

- **Nomogram generation** -- photopigment absorbance templates from Govardovskii et al. (2000), Lamb (1995), and other published template equations
- **Ocular media models** -- age-dependent lens and media transmittance following CIE and van de Kraats and van Norren (2007)
- **Action spectra** -- pre-defined spectral sensitivity functions for all five human photoreceptor classes
- **Spectral utilities** -- ratio spectra derivation, spectrum truncation, template import, and string-to-matrix conversion
- **Template database** -- curated collection of published photoreceptor sensitivity templates

## Quick Start

```bash
git clone https://github.com/petteriTeikari/photoreception_tools
```

In MATLAB:

```matlab
addpath(genpath('photoreception_tools'));

% Generate a melanopsin nomogram
spectrum = generate_spectra(380, 780, 1, 'melanopsin', 480);

% Apply ocular media filtering for a 32-year-old
filtered = apply_ocular_media(spectrum, 32);
```

## Project Structure

```
photoreception_tools/
├── nomogram/                   # Photopigment absorbance template generators
├── ocularmedia/                # Lens and ocular media transmittance models
├── templates/                  # Published photoreceptor sensitivity templates
├── generate_spectra.m          # Main spectrum generation function
├── define_actionSpectra.m      # Standard action spectra definitions
├── derive_ratio_spectra.m      # Pairwise ratio spectra computation
├── clean_ratio_spectra.m       # Ratio spectra post-processing
├── import_spectrumTemplate.m   # Template file import utility
├── convert_spectra_str_to_matrix.m  # Data format conversion
└── truncate_spectrum.m         # Wavelength range truncation
```

## Citation

If you use this software in your research, please cite:

```bibtex
@software{teikari2018photoreceptiontools,
  author = {Teikari, Petteri},
  title  = {{photoreception\_tools}: {MATLAB} Utilities for Nomograms and Ocular Media Filtering},
  year   = {2018},
  url    = {https://github.com/petteriTeikari/photoreception_tools}
}
```

## License

MIT License. See [LICENSE](LICENSE) for details.
