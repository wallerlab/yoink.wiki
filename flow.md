
# Flow

* An input file is read using a [Reader](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemReader.html) 
* then processed using a composite [Processor](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemProcessor.html)
*  and then written by a [Writer](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemWriter.html)


Yoink contains a set of custom processors for you to achieve a number of tasks: 

* BuilderProcessor is a mapper for translating from CML to our own domain model. It carries out a MoleculeTranslator and a ParameterTranslator. 

* RegionizerProcessor separates a molecular system into a number of regions that are requested. This is carried out by using a PreRegionizer, CompositeRegionizer,and a postRegionizer.  

* SmoothnerProcessor computes the QM, MM, and QM/MM components, and scales them according to the chose SmoothnerProcessor. 


## Pesudocode
```
  job.read()
     .process(regionize)
     .process(smoothen)
     .process(cluster)
     .write();
```
# Sequence Diagram

![yoink-sequence](https://cloud.githubusercontent.com/assets/13583117/16172078/9668032e-35b2-11e6-9cdc-0839dbdd1e6d.png)


