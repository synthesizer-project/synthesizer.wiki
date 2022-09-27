## Priority use cases
- Use case 1: cosmological simulation, generate spectra/photometry for all galaxies above 10^8 Msun, with LoS dust attenuation applied. Easy way to read in data for all selected galaxies, parallelise spectra generation and dust 
- Use case 3: cosmological simulation, create images w/PSF applied for subset of galaxies with high SFRs, including dust effects using LoS model. Parallelised image creation, easy setting of parameters of imaging model
- Use case 4: cosmological simulation, generate line emission for galaxy subset, test effect of four different SPS models, and three different IMFs. Define arrays of SPS models and IMF’s up-front, looping through these all handled by the code + parallelised

## Lower priority use cases
- Use case 2: cosmological simulation, generate full spectra for all galaxies above 10^10 Msun, including full dust radiative transfer. Easily create multiple input files for SKIRT or other codes (also run SKIRT and post-process outputs?)

- [Possible] Use case 5: generate full SEDs for simple parametric SFHs. This is currently in my Interrogator module but it uses a lot of the same underlying machinery. 
