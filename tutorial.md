# A simple tutorial for running yoink

Yoink is a program for carrying out adaptive QM/MM calculations. 


## Drag and Drop  

Want something simple?
 
Simply drop a cml file onto the uploader space, and yoink will partition the system for you. 



Once the file has been processed, drag the result file back to your local computer.



This means you can try out yoink, with almost zero effort.


## Web service

Do you want more programatic control?

A fully functioning version of yoink will be made available to use as a web service.

Please click on [Download Scripts](https://wallerlab.github.io/yoink/scripts/scripts.tar.gz)

To make the script executable: 

``` chmod +x yoink_ws ``` 

then

 ```./yoink_ws input```

where ```input``` is you CML input file.

### Local Installation

Do you want something more performant? then try a local installation of yoink. 

```git clone https://github.com/wallerlab/yoink.git```

```cd yoink```

```./gradlew yoink input ``` 

It takes an input (CML format) and processes this to produce an output (CML format).

It's just that simple.





An example on using Yoink is

VCD of terpene in carbon tetrachloride 

Synoposis
The vibrational circular dichroism (VCD) of (1S)-(—)-β-pinene in explicit solvent CCL4 will be calculated. Geometry optimization is performed using a hybrid metaheuristic optimization method. The results will be compared with the experimentally obtained VCD spectrum.

Background

Circular dichroism (CD) is an excellent technique to determine the secondary structure of proteins. The measured CD strongly depends on the molecular conformation. It can be a function of temperature, concentration and chemical environment such as solvents. To obtain meaningful insights one has to consider these factors. CD has been used to estimate secondary structure and folding and binding properties of proteins.**1**  Vibrational circular dichroism (VCD) is the extension of electronic circular dichroism (ECD) from the UV-visible region to the mid-infrared (mid-IR) and near-infrared (near-IR) regions. VCD detects differences in attenuation of left and right circularly polarized light passing through a sample. It provides three-dimensional structural information. VCD spectra can also be simulated using ab-initio calculations, which allows the identification of absolute configurations of small molecules in solution from VCD spectra.  VCD can easily distinguish between enantiomers of chiral molecules and provides detailed information about their conformations. Keiderling and Stephens made the very first observations of near-IR-VCD spectra for camphor in CCl4.  It has been since used to study the structural properties of small organic molecules and now days can be used for polypeptides, proteins, etc. , , 




1.	Analysis by VCD 
Investigation of conformational flexible molecular systems for a variety of combination bands such as C-H bond stretching overtones, C-C stretching, C=C stretching using traditional ab-initio calculations are needed to be extended to hybrid approaches. 

2.	Need of solvent
It has been recently reported that the solution-phase VCD calculations were in better agreement with experimental VCD observations than gas-phase VCD calculations.  
VCD calculations within the polarizable continuum model (PCM) are also investigated to understand conformational effects in CCl4 solution. 

3.	Why terpene
Replacement of organic solvent such as n-hexane by terpenes are considered most feasible alternative for oil extraction. Terpenes are environmentally as green solvents, which can be used for extraction of oil from microalgae.  Recently computational study has been reported on (1S)-(—)-β-pinene and compared with the experimental results.  , , 


Computational details
The focus of this tutorial is on the C-C stretch (1000-1350 cm-1), C=C stretch(1600-1700 cm-1), C-H bend (1400-1500 cm-1), and C-H stretching (2850-3000 cm-1) vibrational modes. 
 
Figure 1 Reprinted from Reference 10, VCD and absorption spectra of (1S)-(—)-β-pinene.
 
Figure 2 VCD and IR spectra of Pinene in CCl4, Reprinted from reference 12.

C-H stretch
Experimental VCD shows the C-H stretch in the range of 2850-3000 cm-1. This stretching mode is a strong mode observed experimentally. This is also validated by calculations as peak amplitudes are larger compared other modes.





C-C stretch
Experimental VCD shows the C-C stretch in the range of 1000-1350 cm-1. Both the pinene molecule and the pinene in explicit solvent exhibit the same behavior, however the peak intensities of pinene with explicit CCl4 are observed to be in better agreement with the experimental mode. 1000-1350 cm-1


C=C stretch
Experimental VCD shows the C=C stretch in the range of 1600-1700 cm-1, where the high intensity peak is ~1640cm-1. Both the pinene molecule and the pinene in explicit solvent exhibit the similar behavior. The range for the stretch for both calculations in the spectra is 1630-1730 cm-1. The high intensity peaks lie at 1700 cm-1 and 1701 cm-1 indicating slight blue shift.


C-H bend
Experimental VCD shows the C-H bend in the range of 1400-1500 cm-1.  The pinene molecule exhibits intensified peak in the range of 1390-1540 cm-1 and pinene in explicit solvent exhibit strong peaks over the range of 1390-1570 cm-1, also the peak intensity and features of the phases observed for pinene with explicit CCl4 is better observed in comparison with the experimental mode.


Reference
1. N. J. Greenfield, Nature protocols, 2007, 1, 2876-3890.
2. F. Gangemi, R. Gangemi, G. Longhi, S. Abbate, Vib. Spectrosc., 2009, 50, 257-267.
3. T. A. Keiderling, P. J. Stephens, Chem. Phys. Lett. 1976, 41(1), 46-48.
4. T. A. Keiderling, Curr. Opin. Chem. Biol., 2002, 6, 682-688.
5. P. Malon, R. Kobrinskaya, T. A. Keiderling, Biopolymers, 1988, 27, 733-746.
6. S. C. Yasui, T. A. Keiderling, Mikrochim. Acta, 1988, II, 325-327.
7. P. L. Polavarapu, G. Scalmani, E. K. Hawkins, C. Rizzo, N. Jeirath, I. Ibnusaud, D. Habel, D. S. Nair, S. Haleema, J. Nat. Prod., 2011, 74, 321-328.
8. C. Cappelli, S. Corni, B. Mennucci, R. Cammi, J. Tomasi, J. Phys. Chem. A., 2002, 106, 12331-12339.
9. C. D. Tanzi, M. A. Vian, C. Ginies, M. Elmaataoui, F. Chemat, Molecules, 2012, 17, 8196-8205.
10. C. Guo, R. D. Shah, J. Mills, R. K. Dukor, X. Cao, T. B. Freedman, L. A. Nafie, Vib. Spectrosc., 2006, 42, 254-272.
11. C. Guo, R. D. Shah, J. Mills, R. K. Dukor, X. Cao, T. B. Freedman, L. A. Nafie, Vib. Spectrosc., 2006, 42, 254-272.
12. J. H. Choi, M. Cho, J. Chem. Theory. Comput., 2011, 7, 4097-4103