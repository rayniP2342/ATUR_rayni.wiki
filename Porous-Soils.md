**Description**

Soil porosity quantifies the ratio between bulk density and particle density important for better understanding of soil water storage and root penetration. Porous soils have higher infiltration rates and thus transmit water through the subsurface more rapidly. This dataset represents soils with porosity between 500-900 mm of water per m of soil. This dataset can used by land and water managers to identify areas for enhanced recharge or water storage. 

**Source Dataset**

Boiko, O., Kagone, S., & Senay, G. (2021). Soil properties dataset in the United States [Data set]. U.S. Geological Survey. https://doi.org/10.5066/P9TI3IS8

**Processing**

The porosity raster was reclassified into 7 grouped classes. Porosity values between 200-299 mm/m were reclassified to 200, values between 300-399 mm/m were reclassified as 300, and so forth up to 900. The reclassified raster was then converted to a shapefile. Polygons with porosity values greater than or equal to 500 were selected and exported to a new shapefile. 

**Spatial Reference **

Scale: Original raster files had spatial resolution of 90 m 

Geographic Coordinate System: WGS 84

Format: Polygon
