Please download the folder [`code/enrichment/`](https://github.com/ualsg/global-streetscapes/tree/main/code/enrichment).

Set up environment with [`requirements-non_cv.txt`](https://github.com/ualsg/global-streetscapes/blob/main/requirements-non_cv.txt).

The notebooks and scripts serve to process the Mapillary and KartaView metadata and enrich them with further geospatial and temporal information, using a variety of external data sources and python packages.

### To reproduce [`sample_data`](https://github.com/ualsg/global-streetscapes/tree/main/code/enrichment/sample_data)

Run the jupyter notebooks in order, i.e. `01_simplemaps.ipynb`, `02_metadata.ipynb`, ..., `10_osm.ipynb` and follow instructions in the notebook to run the respective python scripts as needed.

The current notebooks, scripts, and sample_data demostrates the case of enriching the metadata from [`code/raw_download/sample_output/points.csv`](https://github.com/ualsg/global-streetscapes/blob/main/code/raw_download/sample_output/points.csv), as mentioned in [1 - Download raw data](https://github.com/ualsg/global-streetscapes/wiki/1-Download-raw-data).


### To enrich other data

Please modify the notebooks and scripts to suit your needs.