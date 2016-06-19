
### -	Adaptive QM/MM partitioning methods
Its main feature is to do density based adaptive QM/MM partitioning. Also distance and number based partitioning methods are available. 

| Partitioning    | Citation           | 
| -------------   |-------------|
| Density-based      | Waller, Mark P., et al. "A Density‐Based Adaptive Quantum Mechanical/Molecular Mechanical Method." ChemPhysChem 15.15 (2014): 3218-3225.| 
| Distance-based      | Kerdcharoen, et al. "A QM/MM simulation method applied to the solution of Li+ in liquid ammonia." Chemical physics 211.1 (1996): 313-323.|
| Number-based      | Takenaka, Norio, et al. "The number-adaptive multiscale QM/MM molecular dynamics simulation: Application to liquid water." Chemical Physics Letters 524 (2012): 56-61. | 


 
### -	Smoothing methods
 Methods to alleviate the discontinuity problem:

| Adaptive | Citation |
| ------------- |-------------|
| Buffered Force | Bernstein, Noam, et al. "QM/MM simulation of liquid water with an adaptive quantum region." Physical Chemistry Chemical Physics 14.2 (2012): 646-656. |
| Difference-Based Adaptive Soltuion | Bulo, Rosa E., et al. "Toward a practical method for adaptive QM/MM simulations." Journal of Chemical Theory and Computation 5.9 (2009): 2212-2221.|


### -	Clustering methods
| Clustering | Citation |
| ------------- |-------------|
| Louvain | Vincent D Blondel, Jean-Loup Guillaume, Renaud Lambiotte, Etienne Lefebvre, Journal of Statistical Mechanics: Theory and Experiment 2008 (10), P10008 (12pp) doi: 10.1088/1742-5468/2008/10/P10008 |


### -	Voronoi partition

One challenge in density-based adaptive partitioning is computational expense. Because we want to determine which molecules are interacting with one another, we originally needed to carry out a large number of pairwise calculations. Here we have developed a Voronoi style partitioner in order to carry out one one single calculation on the entire system. 

![voronoi-partition 005](https://cloud.githubusercontent.com/assets/13583117/16172187/89a5f6fc-35b5-11e6-9f4a-ea046e5a696d.jpeg)

![voronoi-partition 006](https://cloud.githubusercontent.com/assets/13583117/16172184/893be9ec-35b5-11e6-9a9b-56da570eeead.jpeg)

![voronoi-partition 008](https://cloud.githubusercontent.com/assets/13583117/16174499/c35d9f26-35f6-11e6-9500-6e292a7880af.jpeg)


