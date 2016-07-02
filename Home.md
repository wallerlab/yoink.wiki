#TOC

# Users

| Page | Description |
| ------------- |-------------|
|[Adaptive QM/MM](https://github.com/wallerlab/yoink/wiki/adaptive) | A short description on how adaptive QM/MM methods work |
|[Features](https://github.com/wallerlab/yoink/wiki/features) | The set of features inside yoink and their corresponding citations  |
|[Options](https://github.com/wallerlab/yoink/wiki/options) | An explanation on each of the important options available in yoink |
|[Tutorial](https://github.com/wallerlab/yoink/wiki/tutorial) | A very short getting started guide on using yoink |
|[Examples](https://github.com/wallerlab/yoink/wiki/examples) | A set of examples that can be used to try out some of the features in yoink |
|[Applications](https://github.com/wallerlab/yoink/wiki/examples) | Research areas where adaptive QM/MM methods have been (or might be) applied. |

# Developers

| Page | Description |
| ------------- |-------------|
|[Structure](https://github.com/wallerlab/yoink/wiki/structure) | An overview of the modules and pacakages |
|[Flow](https://github.com/wallerlab/yoink/wiki/flow) | The sequence of steps carried out in yoink |
|[Testing](https://github.com/wallerlab/yoink/wiki/testing) | An explanation on how testing is achieved in yoink |
|[JavaDocs](https://github.com/wallerlab/yoink/wiki/javadocs) | A description on how to use the javadocs in yoink |
|[Benchmark](https://github.com/wallerlab/yoink/wiki/benchmark) | An overview on how to carry out benchmarks using yoink |
|[Deploy](https://github.com/wallerlab/yoink/wiki/deploy) | An explanation on how to deploy yoink |
|[Road map](https://github.com/wallerlab/yoink/wiki/map) | An overview of upcoming features |



Ideas for the future:

Atomistic/Coarse grained
The challenges faced by researchers investigating QM/MM methods tend to be familiar to the atomistic/coarse-grained community. It therefore comes as no surprise that there is a healthy exchange of ideas between the communities. 







Regions used in adaptive QM/MM and MM/CG modelling.

Partitioning of  a MM/CG (Molecular Mechanics/Coarse-Grained) molecular system can be carried out, with smooth switching between atomistic and a CG  bead representation. 

One idea is to partition the solvent phase into two regions treated by either MM or CG models adaptively using density-based partitioning. Water molecules can be replaced by beads, for example a single interaction site replaces all of the atoms in a single water molecule (1:1 mapping).  The density of pseudo atom is refitted to make it independent of the hydrogen positions. 
 
	A density-based partitioning is then carried out on the sites interacting with the MM Core is defined as the MM/CG Adaptive region. The interaction sites not included in either MM Core or MM/CG Adaptive region are assigned to the region represented by CG model.

	Conversion of the interaction sites belonging to MM Core and those in the MM/CG Adaptive region shown by DORI analysis to interact with MM Core into molecules. Reverse mapping schemes are used for this step.  The protobeads are replaced by water molecules with oxygen of the water sitting exactly where the oxygen of protobead is seated 












If this is achieved, a three-layered approach can be implemented.








