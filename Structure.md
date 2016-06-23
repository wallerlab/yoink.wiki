
# Structure
Subprojects in total:

| Subproject              | Description        | 
| -------------           |------------|
|  yoink-core-api         |contains all the interfaces used in Yoink | 
|  yoink-core-math        |common mathematic operations and functions Yoink needs |
| yoink-core-molecule    |basic description and operation about a molecular system | 
|  yoink-core-cube        |is used to do density analysis for a molecular system| 
|  yoink-core-density     |density and related properties(DORI/SEDD) calculation |
|  yoink-core-region  |calculate and define all regions| 
|  yoink-core-adaptive    |calculate smoothing factors for the buffer region|
| yoink-core-batch    |set up and execute adaptive QM/MM partitioning |
| yoink-core-plugin    |set up and execute external plugins |


Yoink is based on Spring batch. The jobs are read, processed, and written. 




# Sequence Diagram

![yoink-sequence](https://cloud.githubusercontent.com/assets/13583117/16172078/9668032e-35b2-11e6-9cdc-0839dbdd1e6d.png)

### -	Regionizer zoom-in


![regionizer](https://cloud.githubusercontent.com/assets/13583117/16174495/837cf370-35f6-11e6-8d60-218d1eb4b12f.png)



An input is read using a [ItemReader](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemReader.html) and processed using a composite [ItemProcessor](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemProcessor.html) before being written by a [ItemWriter](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemWriter.html)

Yoink has two types of Readers currently configured. A file based and a Jms based reader.

Yoink has a set of custom processors for a number of tasks: 

* BuilderProcessor is a mapper for translating from CML to our own domain model. It carries out a MoleculeTranslator and a ParameterTranslator. 

* RegionizerProcessor separates a molecular system into a number of regions that are requested. This is carried out by using a PreRegionizer, CompositeRegionizer,and a postRegionizer.  

* SmoothnerProcessor computes the QM, MM, and QM/MM components, and scales them according to the chose SmoothnerProcessor. 

The parameter based which includes the distance, number and size based variants. The two variants extend the parent ParamterBasedRegionizer. 


The density based which includes DensityBasedRegionizer and  AdaptiveRegionizer (delegates to a density partitioner)


the density, dori and sedd variants. THe variants all extend the InteractionBasedRegionizer. 

THe regionizers are themselves using a composite pattern, with components being used. Example components include

THe smootheners are for adaptive qm/mm. there are a number of options. Hotspot, pap, sap, buffered...etc
 
