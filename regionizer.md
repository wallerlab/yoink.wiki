# Regionizer

## Background

A regionizer places each and every molecule in a molecular system into each of the request regions.

This criteria is based on user-definable parameters (e.g. distance) or on a density-based analysis on the molecular system.   

## Variants

The **ParameterPartitioner** includes the **Distance**, **Number** and **Size** Processors.

The **DensityPartitioner**  includes  **DensityRegionizer** is  is for **electronic**, **DORI** and **SEDD** based analysis. 


## Code example:

Spring:
``` 
 @Autowired 
 Regionizer regionizer;

 public Job regionize(Job job){
     return regionizer.regionize(job);
 }
```


## Impl. Details:

The density based regionizers are currently the DensityBasedRegionizer and  AdaptiveRegionizer  extend the **InteractionBasedRegionizer**. These regionizers delegate to a density partitioner, and are themselves using a composite pattern, with  **Density**, **DORI** and **SEDD**  based components.



![](https://cloud.githubusercontent.com/assets/13583117/16174495/837cf370-35f6-11e6-8d60-218d1eb4b12f.png)
