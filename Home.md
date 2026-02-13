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

After installing the required packages and loading the necessary settings,
the `launcher.sh` file must be configured with the required static input data.

The `launcher.sh` script manages the execution of the workflows used to
generate climatologies for the 16 Mediterranean sub-basins, as shown in
the following figure. Since the request of data could take long time, a yearly-month request is performed.

<img width="679" height="334" alt="Screen Shot 2026-01-13 at 18 14 11" src="https://github.com/user-attachments/assets/f0d1bac7-dbae-4b23-a295-129b8ea1886a" />

details at: https://docs.google.com/presentation/d/1sG0eqWFGxmVoAX3iyQ9XM9xfU68O35zzD1a3cw0XOH0/edit?slide=id.g3afa123eb3a_0_81#slide=id.g3afa123eb3a_0_81
 
