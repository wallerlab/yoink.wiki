# Partitioner

A partitioner performs analysis and adds molecules to the regions:

**Distance Partitioner**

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