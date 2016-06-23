#Builder

A builders task is to map the input CML file to a yoink domain model. 

This is currently carried out as a two step process.

Firstly, the molecular system is translated to a MolecularSystem. 

```
<?xml version="1.0"?>
<cml xmlns="http://www.xml-cml.org/schema">
<!-- <molecule id="Region Name" ref="smooth factor for buffer molecules"> -->
   <moleculeList>
     <molecule id="MM">
       <atomArray>
	 <atom id="11" elementType="O" x3="4.790" y3="5.670" z3="17.230"></atom>
	 <atom id="12" elementType="H" x3="4.270" y3="5.950" z3="16.470"></atom>
	 <atom id="13" elementType="H" x3="4.430" y3="4.820" z3="17.460"></atom>
	</atomArray>
      </molecule>
   </moleculeList>
</cml>
```

To create a fully populated MolecularSystem

```
/**
 * this interface is for domain model MolecularSystem
 */
public interface MolecularSystem {

	/**
	 * get all the atoms in the molecule system
	 * 
	 * @return a list of atoms, -
	 *         {@link Atom}
	 */
	List<Atom> getAtoms();

	/**
	 * get all molecules in the molecule system
	 * 
	 * @return a lsit of molecules, -
	 *         {@link Molecule}
	 */
	 List<Molecule> getMolecules();

}
```


Secondly, the optional parameters inside the CML file are then translated to a parameters domain model. 

``` 
 <parameterList title="parameters">
    <parameter name="NUMBER_QM" value="8" />
    <parameter name="NUMBER_BUFFER" value="0" />
    <parameter name="DISTANCE_QM" value="5" />
    <parameter name="DENSITY_ASR_QM" value="0.000001" />
    <parameter name="DENSITY_DORI" value="0.0001" />
    <parameter name="DENSITY_SEDD" value="0.1" />
    <parameter name="SEDD" value="2" />
    <parameter name="DORI" value="0.9" />
    <parameter name="DENSITY_RATIO_MIN" value="0.064" />
    <parameter name="DENSITY_RATIO_MAX" value="15.67" />
    <parameter name="DENSITY_ASR_QMCORE" value="0.0001" />
    <parameter name="DISTANCE_BUFFER" value="0.9" />
    <parameter name="DENSITY_BUFFER" value="0.0000001" />
    <parameter name="DENSITY_QM" value="0.001" />
    <parameter name="REGION_CUBE" value="ADAPTIVE_SEARCH" />
    <parameter name="SEDD_STEPSIZE" value="0.9 0.9 0.9" />
    <parameter name="DORI_STEPSIZE" value="0.5 0.5 0.5" />
    <parameter name="PARTITIONER" value="NUMBER" />
    <parameter name="SMOOTHNER" value="ABRUPT" />
    <parameter name="JOB_NAME" value="number_abrupt" />
    <parameter name="OUTPUT_FOLDER" value="./outputs" />
</parameterList>
```

## Example code
 

```
@Autowired 
Translator molecularTranslator;

@Autowired 
Translator parameterTranslator;

Job job = new Job();
job.setMolecularSystem(molecularTranslator.translate(input));
job.setParameters(parameterTranslator.translate(input);
```
