This repository contains scripts to generate neural-network-based climatologies
using the `argopy` package and BGC-Argo observations.

To generate the climatologies, the following Python packages (and their
dependencies) must be installed. Installation is available via `pip`:

- argopy
- bitsea

The `utils` directory contains scripts to prepare the working environment:

- `download_canyonMed_static.py`: after installing the `argopy` package,
  additional `.txt` files must be downloaded. These files contain the
  weights of the CANYON-MED neural network model and are **not**
  automatically installed via `pip`.

- `sequence.sh`: script used to load and initialize the Python environment.
