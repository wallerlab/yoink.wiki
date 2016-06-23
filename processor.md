Yoink contains a set of custom processors for you to achieve a number of tasks:

BuilderProcessor is a mapper for translating from CML to our own domain model. It carries out a MoleculeTranslator and a ParameterTranslator.

RegionizerProcessor separates a molecular system into a number of regions that are requested. This is carried out by using a PreRegionizer, CompositeRegionizer,and a postRegionizer.

SmoothnerProcessor computes the QM, MM, and QM/MM components, and scales them according to the chose SmoothnerProcessor.