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