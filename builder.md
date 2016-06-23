#Builder

A builders task is to map the input CML file to a yoink domain model. 

This is currently carried out as a two step process.

Firstly, the molecular system is translated to a MolecularSystem. 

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