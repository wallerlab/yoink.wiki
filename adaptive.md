We recently reviewed [Adaptive QM/MM Methods](http://onlinelibrary.wiley.com/doi/10.1002/wcms.1255/abstract). This review presents a general summary of the currently available adaptive QM/MM methods. It contains a list of the applications that have been carried out using adaptive QM/MM methods. Finally, the review highlights where a interested reader can find access to scientific codes that contain various adaptive QM/MM methods. 

## Challenge
Traditionally, hybrid quantum mechanical/molecular mechanical (QM/MM) methods have been based on a rigid partitioning of the active region and the environment. However, during long molecular dynamics simulations, problems can occur when the molecules diffuse between the regions. This results in a system in which molecules assigned to the QM layer become far away from the active site, but are still being treated at a high level of theory. The MM solvent molecules can then diffuse into the cavities left by the QM molecules, and hence the solvent atoms immediately neighbouring the solute are subsequently treated at an inadequately low level of theory.

## Adaptive Multi-scale Methods
To overcome this shortcoming and to investigate non-localized active regions more accurately, on-the-fly switching (i.e. adaptive QM/MM) is of great interest to the modelling community. In adaptive schemes, the QM and MM assignments of molecules are not rigid, and molecules can therefore freely change layers by re-partitioning the system throughout a simulation.

### Partitioning
Partitioning the system into QM and MM regions is reliant upon a partitioning criterion, and to date adaptive schemes can be categorized as either distance-based or number-based  approaches. This former scheme defines the distance cut-off between the position of each molecule and the centre of QM core region, and the later scheme is defined by predefining the total number of molecules that are incorporated into the QM region.

We have been developing alternative partitioning schemes for adaptive QM/MM. We have labelled them as DBA (Density-Based Adaptive)-QM/MM. This type of scheme requires a model of the density for both the QM and the MM regions, and the simplest approach is to assume an atom-centred superposition of spherical gas-phase neutral atomic densities, i.e. a promolecular density. 

The non-covalent interaction (NCI) index was originally introduced by Johnson and co-workers,  for studying hydrogen bonding, dispersion, and steric clashes in quantum chemically derived electron densities. We have now re-cast the NCI index to be our first density based partitioning criteria for adaptive QM/MM investigations of chemical systems. 



![dna_adaptiveqmmm](https://cloud.githubusercontent.com/assets/13583117/16537838/1984f05c-4042-11e6-99f7-79dc8193adcd.jpeg)



Move this to README:
When investigating an explicitly solvated system using quantum mechanical(QM)/ molecular mechanical(MM) molecular dynamics (MD) simulations, QM molecules can diffuse out into the MM region, this enables a concurrent movement of MM molecules in to fill this void. The traditional rigid partitioning of the QM and MM regions means that the expensive QM calculation is then performed on a very diffuse system, and the less well-described (e.g. non-polarizable) MM molecule are in the area of interest. This obviously presents a less than ideal situation. Not surprisingly, recent developments have addressed this issue by investigating adaptive schemes (i.e. non-rigid partitioning of molecules into either region).  

The addition of the adaptive component (molecules can switch layers) requires thoughtful solutions to effectively partition ‘on-the-fly’ and an energy conserving description of the system for when such molecular switch regions. Different strategies (Link) of partitioning with adaptive descriptions are implemented in YOINK.  The use of ‘healing regions’ where molecules are gradually converted from one layer to another are also implemented(Link). 


