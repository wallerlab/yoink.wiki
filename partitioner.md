# Partitioner

A partitioner performs analysis and adds molecules to the regions:

**Distance Partitioner**

Two thresholds are taken as user supplied inputs: qmThreshold and  bufferThreshold. Any molecule in the NON_QM_CORE region that is below the QmThreshold is placed into the adaptive QM region. If the molecule is above the QM Threshold, but below the Buffer threshold, then it is placed into the Buffer region. The center of mass is taken as the center of mass of 

```
regions.get(NONQM_CORE).forEach(molecule -> {
    double distance = closestDistance.calculate(centerOfMass, molecule);
    if (distance < qmThreshold) qmAdaptive.add(molecule);
    else if (distance < bufferThreshold) buffer.add(molecule);
}) 
```

**Number Partitioner**

Two thresholds are taken as user supplied inputs: qmNumber and BufferNumber. The molecules are sorted accorrding to the closest atom in each molecule to the center of the QM core region.  Then the molecules from the closest up to the QM number are included in the QM region, and the next molecule up to the buffer number are added into the buffer region.
  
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


![adaptive_film](https://cloud.githubusercontent.com/assets/13583117/16509963/93121978-3f74-11e6-8fde-66536b8d5e0b.png)