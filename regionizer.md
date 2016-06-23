# Regionizer

## Background

A regionizer's job to place each and every molecule in a molecular system into each of the available regions.

This criteria is based on user-definable parameters or on an analysis on the molecular system.   

## Variants

The **parameter-based** which includes the **Distance**, **Number** and **Size** Processors.

The **density-based**  is simply **DensityRegionizer** is a composite **BufferRegionizer** **ParamterBasedRegionizer**.

The DensityPartitioner is for adaptive search region.
The IntegrationParitioner is for DORI and SEDD based analysis. 



## Code example:

Java:
``` 
 Regionizer regionizer = new CompositeRegionizer();

 public Job regionize(Job job){
     return regionizer.regionize(job);
 }
```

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
