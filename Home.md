Welcome to the DDA-final20 wiki!

# What is the Discrete-Dipole approximation? 

 - Technique for solving scattering problems of arbitrary geometry
 - Approximate target as a discrete array of polarizable points [1]
   - This is really the only approximation
   - As shown below from  as approximating a sphere[2]
   - ![image-20201216132152262](images/firefox_tfyUFSzNms.png)
   - N is the number of the points in the array, a<sub>eq</sub>  is the effective radius of each point.
- We only require the geometry of the target (**r**<sub>j</sub> ) and the dipole polarizations &alpha;<sub>j</sub> where j is the dipole

# Other Methods

- Numerically approximate the integrals for Maxwell's equations
  - Hard to correct for O([(kd)<sup>2</sup>]) corrections where d is the dipole spacing and k is &omega;  / c [1]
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
- Assign polarizability &alpha;<sub>j</sub>

# Dipole Polarization 

- For simplicity  we will use the Clausius-Mossotti polarizabilities (it was good enough for Purcell it's good enough for a school project) [1]: 
  - 3d<sup>2</sup> /(4 pi) (3(&epsilon; )<sub>j</sub> - 1)/(&epsilon;<sub>j</sub> + 2)
- Now we know that the polarization of each dipole is **P**<sub>j</sub> = &alpha;<sub>j</sub> **E**<sub>j</sub>
  - Where **E**<sub>j</sub> is the electric field at position **r**<sub>j</sub> 
- Now for the more scattering related parts take the incidence wave energy to be 
  - **E**<sub>inc,j</sub> = **E**<sub>0</sub> exp(i**k** * - i&omega;t)
  - The electric field at a point **r**<sub>j</sub> is [1]
    - **E**<sub>j</sub> = **E**<sub>inc,j</sub> - &Sigma;<sub>k is not j</sub>**A**<sub>jk</sub> **P<sub>k</sub>
    - Where **A**<sub>jk</sub> = exp(ikr<sub>jk</sub>)/r<sub>jk</sub> *(k<sup>2</sup>(r<sub>ujk</sub>r<sub>ujk</sub> - **1** )+ (ikr<sub>ujk</sub>-1)/r<sub>ujk</sub><sup>2</sup>(3r<sub>jk</sub>r<sub>jk</sub> - **1**)
      - Where r<sub>jk</sub> = |**r**<sub>j</sub>-**r**<sub>k</sub> |, r<sub>ujk</sub> is it's unit vector and **1** is the ID matrix. Also this is for all cases where j does not equal k
        - If j = k **A**<sub>jj </sub> is set to 1/&alpha;<sub>j</sub>
    - We get the system of equations
    - &Sigma;<sup>N</sup><sub>k=1</sub>**A**<sub>jk</sub> **P**<sub>k</sub> = **E**<sub>inc,j</sub> 
      - For the purposes of the project this is all that is needed

# How to solve our systems of equations?

- While we can use LU decomposition it is bad because it needs to store too much information and would be O(N<sup>3</sup>) [1]
- Use Complex-Conjugate Gradient Method from [2] 
  - to solve system Cx=y
  - use an inital guess of 0 [1]
  - set z = C<sup>+</sup> y
  - g<sub>0</sub> = z-C<sup>+</sup>Cx<sub>0</sub> = z
  - p<sub>0</sub> = g<sub>0</sub> 
  - w<sub>0</sub> = Cx<sub>0</sub> = 0
  - v<sub>0</sub> = Cp<sub>0</sub>
  - and then iterate over to get
  - &alpha;<sub>i</sub> = (<g<sub>i</sub>|g<sub>i</sub>>)/(<v<sub>i</sub>|v<sub>i</sub>>)
  - x<sub>i+1</sub> = x<sub>i</sub> + &alpha;<sub>i</sub> p<sub>i</sub>
  - w<sub>i+1</sub> = w<sub>i</sub> + &alpha;<sub>i</sub> v<sub>i</sub>
  - g<sub>i+1</sub> = z - C<sup>+</sup> w<sub>i+1</sub>
  - &beta;<sub>i</sub> = (<g<sub>i+1</sub>|g<sub>i+1</sub>>)/(<g<sub>i</sub>|g<sub>i</sub>>)
  - p<sub>i+1</sub> = g<sub>i+1</sub> + &beta;<sub>i</sub> p<sub>i</sub>
  - v<sub>i+1</sub> =C g<sub>i+1</sub> + &beta;<sub>i</sub> v<sub>i</sub>

# Stuff for scattering
C<sub>scattering</sub> = 4&pi;k/|**E**| <sub>0</sub>&Sigma;<sub>j=1</sub><sup>N</sup>[Im(**E**<sub>inc,j</sub><sup>+</sup> * **P**<sub>j</sub>) - Im(**P**<sub>j</sub> * (&alpha;<sup>-1</sup>)<sup>+</sup>**P**<sub>j</sub><sup>+</sup>) - 2/3 k<sup>3</sup> |**P**<sub>j</sub>|<sup>2</sup>]
# What could have been better

- better understanding of numerical methods to implement the gradient method
- write in c++ if I want to use it for scattering equations
- start early
  - :(


# References
[1] Discrete-dipole approximation for scattering calculations", B. T. Draine and P. J. Flatau, J. Opt. Soc. Am. A, Vol. 11, No. 4, 1491, (April 1994)

[2] Draine, B. T. (1988). The discrete-dipole approximation and its application to interstellar graphite grains. The Astrophysical Journal, 333, 848. doi:10.1086/166795 

