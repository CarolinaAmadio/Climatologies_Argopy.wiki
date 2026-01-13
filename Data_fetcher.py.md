# Mediterranean Neural-Network Derived Variables

This script generates neural-network-derived biogeochemical variables 
for all major Mediterranean sub-basins using BGC-Argo observations 
and the `argopy` package.

## Key Features
- Fetches DOXY (dissolved oxygen) profiles from BGC-Argo within a 
  predefined Mediterranean rectangle.
- Subsets the data for 16 Mediterranean sub-basins using `bitsea`.
- Applies the CANYON-MED neural network model to estimate 
  additional variables: PO4, NO3, DIC, AT, pHT, SiOH4.
- Converts concentrations to density-weighted units when appropriate.
- Converts point data into vertical profiles for each sub-basin.
- Saves each sub-basin profile as a NetCDF file in a structured 
  output directory.

## Usage

```bash
python Data_fetcher.py --year 1999 --outdir /path/to/output
