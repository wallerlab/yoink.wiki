Set of examples for Yoink

| Download | Description |
| ------------- |-------------|
|[aro.xml.gz](https://github.com/wallerlab/yoink/files/322765/aro.xml.gz) | A small example for?? |
|[bro.xml.gz](https://github.com/wallerlab/yoink/files/322768/bro.xml.gz) | Another small example for?  |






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

Yoink was developed using explicitly solvated models (e.g. solvated glycine).The ability to model explicitly solvated models offers many advantages prior to, or in conjunction with full QM modelling in the gas phase. The complementarity of these two methods enables an efficient strategy to decompose the structural and functional consequences of the solvent, in a sensible time frame competitive with experimentalists.

![Glycine in Water](https://cloud.githubusercontent.com/assets/13583117/16537842/3a898d62-4042-11e6-86fa-b6e706ba844b.jpg)![Cyclic tri-peptide dimer in water](https://cloud.githubusercontent.com/assets/13583117/16538060/9f80634c-4049-11e6-994d-f0d2d645f0c3.png) a) A example partitioning of QM(vdW radii)/MM(thick tube)/CG(thin wire) for a small polypeptide in explicit solvent. 


We are now extending Yoink to study extremely large biomolecules such as DNA or (metallo)-proteins.  Preliminary studies are extremely promising, and such a method is indeed needed.

