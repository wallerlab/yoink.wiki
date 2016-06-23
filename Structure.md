
# Structure
Subprojects in total:

| Subproject              | Description        | 
| -------------           |------------|
|  yoink-core-api         |contains all the interfaces used in Yoink | 
|  yoink-core-batch       |set up and execute adaptive QM/MM partitioning |
|  yoink-core-molecule    |basic description and operations for a molecular system | 
|  yoink-core-region      |calculate and define all regions| 
|  yoink-core-cube        |is used to do density analysis for a molecular system| 
|  yoink-core-density     |density and related properties(DORI/SEDD) calculation |
|  yoink-core-adaptive    |calculate smoothing factors for the buffer region|
|  yoink-core-cluster     |contains all of the clustering infrastructure|
|  yoink-core-math        |common mathematic operations and functions Yoink needs |
|  yoink-core-plugin      |set up and execute external plugins |


Yoink is based on Spring batch. The jobs are read, processed, and written. 





