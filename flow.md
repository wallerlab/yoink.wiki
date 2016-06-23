
# Regionizer zoom-in

* An input file is read using a [ItemReader](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemReader.html) 
* then processed using a composite [ItemProcessor](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemProcessor.html)
*  and then written by a [ItemWriter](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemWriter.html)

Yoink has two types of Readers currently configured. A file based and a Jms based reader.

Yoink contains a set of custom processors for you to achieve a number of tasks: 

* BuilderProcessor is a mapper for translating from CML to our own domain model. It carries out a MoleculeTranslator and a ParameterTranslator. 

* RegionizerProcessor separates a molecular system into a number of regions that are requested. This is carried out by using a PreRegionizer, CompositeRegionizer,and a postRegionizer.  

* SmoothnerProcessor computes the QM, MM, and QM/MM components, and scales them according to the chose SmoothnerProcessor. 




# Sequence Diagram

![yoink-sequence](https://cloud.githubusercontent.com/assets/13583117/16172078/9668032e-35b2-11e6-9cdc-0839dbdd1e6d.png)


