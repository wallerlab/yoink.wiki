
# Structure
Subprojects in total:

| Subproject              | Description        | 
| -------------           |------------|
|  yoink-core-api         |contains all the interfaces used in Yoink | 
|  yoink-core-math        |common mathematic operations and functions Yoink needs |
| yoink-core-molecular    |basic description and operation about a molecular system | 
|  yoink-core-cube        |is used to do density analysis for a molecular system| 
|  yoink-core-density     |density and related properties(DORI/SEDD) calculation |
|  yoink-core-regionizer  |calculate and define all regions| 
|  yoink-core-adaptive    |calculate smoothing factors for the buffer region|
| yoink-core-bootstrap    |set up and execute adaptive QM/MM partitioning |


Yoink is based on Spring batch. The jobs are read, processed, and written. 




# Sequence Diagram

![yoink.png](https://github.com/wallerlab/yoink/blob/master/yoink-sequence.png)


### -	Regionizer zoom-in


![regionizer.png](https://github.com/wallerlab/yoink/blob/master/regionizer.png)