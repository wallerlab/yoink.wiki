# Partitioner

A partitioner performs analysis and groups:

distancePartitioner implements Partitioner.

```
regions.get(NONQM_CORE)
       .forEach(molecule -> {
                  double distance = closestDistance.calculate(centerOfMass, molecule);
		  if (distance < qmThreshold) qmAdaptive.add(molecule);
		  else if (distance < bufferThreshold) buffer.add(molecule);
               }) 
```