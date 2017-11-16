Welcome to the HI_TRM_Test_Database wiki!

We will use the wiki space to define what the database should test and cover.

# Test Cases
## Testing Case 1:

No priors, the software is supposed to run and determine reliability fully self-consistent. This means that all the software is given is a Data Cube/Velocity Field with the guarantee it contains a single source. This is the ideal case. 

Ranges to be tested:
- No. Beams across major axis.
- No. Beams across minor axis/inclination
- Shape of the rotation curve
- Shape of PA and Inclination as function of radius.
- Non-circular motions, i.e streaming motions in bars, arms and radial motions.   

This means that the Artificial galaxies need to cover these instances. Thus a range in sizes in beams, a range in inclination, Different rotation curves, A set of more advanced models with spiral arms, bars and radial motions.

## Testing Case 2:
SoFiA (Or some other standardized) priors, priors could be the PA, Inclination, Maximum Radius and Central coordinates. 

Ranges to be tested:

- No. Beams across major axis.
- No. Beams across minor axis/inclination
- Shape of the rotation curve
- Shape of PA and Inclination as function of radius.
- Non-circular motions, i.e streaming motions in bars, arms and radial motions.   

Any additional requirements on the database? 

## Testing Case 3:
Correct priors, the known PA, Inclination, Maximum Radius and Central coordinates are provided to the software.

Ranges to be tested:

- No. Beams across major axis.
- No. Beams across minor axis/inclination
- Shape of the rotation curve
- Shape of PA and Inclination as function of radius.
- Non-circular motions, i.e streaming motions in bars, arms and radial motions. 

Should there be unresolved galaxies in the database for this case?

# Evaluation

What will constitute a good/ accurate fit? Should errors be taken into account or ignored as none have proper errors. Should the fits be radially evaluated? Is only the rotation curve important or is the inclination and PA as well. Is run time an issue?

# Database

What type of galaxies should the database contain and how many? A bit of this is set up in the test cases but on this page we will make a numerical assessment.

# Software to be Tested

- FAT
- 3D-Barolo
- 2DBAT
- GBKFIT
- DiskFit (Automated?)
- VelFit (Automated?)
- Rotcur (Automated?)
- Galactus ? 


