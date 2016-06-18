####Note: Yoink should be rebuilt using the above gradle command anytime changes are made to the source code.

After the building phase is completed, the executable jar file can be found in:

`build/libs/Yoink-{version}.jar`

In order to read java documentation use the following command:

`./gradlew alljavadoc`

then open file `build/docs/javadoc/index.html` with web browser

###3. Input Preparation

* The Yoink program scans all *.xml files in the folder inputs (default) to find any job requests that will be processed by Yoink.
* There are some example xml input files in `./src/main/resources`
* The required xml file is in the format of [CML](http://www.xml-cml.org/). In the beginning, we need to predefine the fixed QM core and the rest as MM, see example below.	
* For every molecular system, we can define specific parameters in the section of parameterList in xml file. 
* #### Note: The `application.properties` file contains default parameters.

###4. Run

`java -jar  Yoink-{version}.jar`

After it starts, it will keep looking for *.xml files in the input folder and execute corresponding jobs unless the user terminates it.

###5. Result
* The results will be written as *.xml files in the output folder. The ID of molecule represents the region to which it belongs.
* The QM region includes molecules labelled as: QM_CORE_FIXED,QM_CORE_ADAPTIVE,QM_ADAPTIVE
* The MM region includes molecules labelled as: MM_NOBUFFER, BUFFER
* The smoothing factors are shown as a PropertyList in the output xml files.


# Examples
1. after gradle build is finished, go to folder "examples"

 `cd examples `

2.  copy the executable jar file "build/libs/Yoink-{version}.jar" to current folder

 ` cp  ../build/libs/Yoink-{version}.jar ./ `

3. make a new folder called "inputs"

 ` mkdir inputs `

4. copy example input xml files in "src/main/resources" to new built folder "./inputs"

 ` copy ../src/main/resources/* ./inputs`

5. make a new folder called "outputs"

 ` mkdir outputs`

6. run examples

   do do adaptive QM/MM paritioning, set spring.batch.job.names=batch in `application.properties` file
   
   to do clustering based on non-covalent interaction, set spring.batch.job.names=clustering
   
 ` java -jar Yoink-{version}.jar`


