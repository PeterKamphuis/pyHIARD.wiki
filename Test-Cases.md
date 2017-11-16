This page details how the codes should be tested and will provide links to the out comes. As for some Surveys ancillary data might be available it might be prudent to test how the software performs when different parameters are provided and fixed. For now the following cases are suggested. We should however discuss whether in the cases where priors are allowed we should give all priors and only determine the RC or whether priors that are harder to obtain (Such as inclination should be scrambled or entered with a fixed offset to see what the software does.)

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

