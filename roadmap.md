# Road map

Activity	| 0.1	| 0.2	| 0.3	|0.4	| 0.5	| 0.6	
-------------| ------------- |-------------|-------------|-------------|-------------|-------------|
Chemical examples| 						
Code scaffolding |						
Produce code  	 |						
Code debugging | 							
Applications  |						
Code deployment | 						


# Ideas for the future

## Atomistic/Coarse grained
The challenges faced by researchers investigating QM/MM methods tend to be familiar to the atomistic/coarse-grained community. It therefore comes as no surprise that there is a healthy exchange of ideas between the communities. 







Regions used in adaptive QM/MM and MM/CG modelling.

Partitioning of  a MM/CG (Molecular Mechanics/Coarse-Grained) molecular system can be carried out, with smooth switching between atomistic and a CG  bead representation. 

![1](https://cloud.githubusercontent.com/assets/13583117/16538800/8d2f05be-4061-11e6-9bf1-cd6a4221aabf.png)

One idea is to partition the solvent phase into two regions treated by either MM or CG models adaptively using density-based partitioning. Water molecules can be replaced by beads, for example a single interaction site replaces all of the atoms in a single water molecule (1:1 mapping).  The density of pseudo atom is refitted to make it independent of the hydrogen positions. 

![2](https://cloud.githubusercontent.com/assets/13583117/16538801/8d2fbe3c-4061-11e6-9587-e9c051aa09de.png)
 
A density-based partitioning is then carried out on the sites interacting with the MM Core is defined as the MM/CG Adaptive region. The interaction sites not included in either MM Core or MM/CG Adaptive region are assigned to the region represented by CG model.

Conversion of the interaction sites belonging to MM Core and those in the MM/CG Adaptive region shown by DORI analysis to interact with MM Core into molecules. Reverse mapping schemes are used for this step.  The protobeads are replaced by water molecules with oxygen of the water sitting exactly where the oxygen of protobead is seated 


If this is achieved, a three-layered approach can be implemented.

![three](https://cloud.githubusercontent.com/assets/13583117/16538802/8d8a1ac6-4061-11e6-92ca-0002443fba38.png)