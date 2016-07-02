# Partitioner

A partitioner performs analysis and adds molecules to the regions:

![2nd_image_partitioning](https://cloud.githubusercontent.com/assets/13583117/16537836/0f4a5672-4042-11e6-9824-c14c7d19d587.png)

**Distance Partitioner**

Two thresholds are taken as user supplied inputs: qmThreshold and  bufferThreshold. Any molecule in the NON_QM_CORE region that is below the QmThreshold is placed into the adaptive QM region. If the molecule is above the QM Threshold, but below the Buffer threshold, then it is placed into the Buffer region. The center of mass is taken as the center of mass of 

![a](https://cloud.githubusercontent.com/assets/13583117/16537862/8775a5f6-4043-11e6-96a8-63f90599f54c.png)
**Distance**

```
regions.get(NONQM_CORE).forEach(molecule -> {
    double distance = closestDistance.calculate(centerOfMass, molecule);
    if (distance < qmThreshold) qmAdaptive.add(molecule);
    else if (distance < bufferThreshold) buffer.add(molecule);
}) 
```

**Number Partitioner**

Two thresholds are taken as user supplied inputs: qmNumber and BufferNumber. The molecules are sorted accorrding to the closest atom in each molecule to the center of the QM core region.  Then the molecules from the closest up to the QM number are included in the QM region, and the next molecule up to the buffer number are added into the buffer region.
  
![b](https://cloud.githubusercontent.com/assets/13583117/16537864/880e63a4-4043-11e6-9384-1382d0a6db18.png)
**Number**

```
sortedMolecules = regions.get(NONQM_CORE).sorted((molecule1, molecule2) -> {
    Double distance1 = closestDistance.calculate(centerOfMass, molecule1);
    Double distance2 = closestDistance.calculate(centerOfMass, molecule2);
    return distance1.compareTo(distance2);})
  . limit(bufferThreshold);
  .collect()
}

qmAdaptive = sortedMolecules.subList(0, qmNumber);
buffer = sortedMolecules.subList(qmNumber, bufferNumber);
```


#Density
We have developed an efficient density-based adaptive QM/MM partitioning methods for complex chemical systems. We have implemented the recently developed density overlap region identifier. We also implemented an efficent Voronoi partitioning method. An adaptive search region lowers the computational time by reducing the size of the system included for DORI interaction analysis, which effectively enables biomacromolecules to be studied in the future.

![c](https://cloud.githubusercontent.com/assets/13583117/16537867/881186c4-4043-11e6-935b-c8c1af1a6303.png)
** Density **


These developments are bringing us significantly closer to reaching the goal of Adaptive QM/MM based molecular dynamics simulations using interaction based partitioning. Density based partitioning is now comparable in computational expense to the simple distance criteria, but enables a partitioning to take place using a much richer model of molecular interactions.