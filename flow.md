
# Flow

* An input file is read using a [Reader](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemReader.html) 
* then processed using a composite [Processor](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemProcessor.html)
*  and then written by a [Writer](http://docs.spring.io/spring-batch/trunk/apidocs/org/springframework/batch/item/ItemWriter.html)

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


