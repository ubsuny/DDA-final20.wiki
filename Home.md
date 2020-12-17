Welcome to the DDA-final20 wiki!

# What is the Discrete-Dipole approximation? 

 - Technique for solving scattering problems of arbitrary geometry
 - Approximate target as a discrete array of polarizeable points [1]
   - This is really the only approximation
   - As shown below from  as approximating a sphere[2]
   - ![image-20201216132152262](images/firefox_tfyUFSzNms.png)
   - N is the number of the points in the array, a<sub>eq</sub>  is the effective radius of each point.
- We only require the geometry of the target (**r**<sub>j</sub> ) and the dipole polarizations alpha<sub>j</sub> where j is the dipole

# Other Methods

- Numerically approximate the integrals for Maxwell's equations
  - Hard to correct for O([(kd)<sup>2</sup>]) corrections where d is the dipole spacing and k is omega / c [1]
  - however methods are equivalent for low kd [1]

# Limitations 

- Large values of reflective index will make it less accurate because while we can simply increase N eventually it because computationally impossible.
- Also we restrict ourselves to cubic lattices if we want to use FFT acceleration [1] (not covered elsewhere for this project)

# Dipole Array

Use this algo from [1]  (taken kinda verbatim sorry)

- Generate trial lattice with space d and coordinate near origin (x0,y0,z0)
- only define array in volume V of target
- maximize goodness of fit wrt to d and (x0,y0,z0)
- rescale array so d = (V/N)<sup>1/3</sup> 
- Assign polarizability alpha<sub>j</sub>

# Dipole Polarization 

- For simplicity  we will use the Clausius-Mossotti polarizabilities (it was good enough for Purcell it's good enough for a school project) [1]: 
  - 3d<sup>2</sup> /(4 pi) (3(epsilon)<sub>j</sub> - 1)/(epsilon<sub>j</sub> + 2)
- 




# References
[1] Discrete-dipole approximation for scattering calculations", B. T. Draine and P. J. Flatau, J. Opt. Soc. Am. A, Vol. 11, No. 4, 1491, (April 1994)

[2] Draine, B. T. (1988). The discrete-dipole approximation and its application to interstellar graphite grains. The Astrophysical Journal, 333, 848. doi:10.1086/166795 