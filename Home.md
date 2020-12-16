Welcome to the DDA-final20 wiki!

# What is the Discrete-Dipole approximation? 

 - Technique for solving scattering problems of arbitrary geometry
 - Approximate target as a discrete array of polarizeable points [1]
   - This is really the only approximation
   - As shown below from  as approximating a sphere[2]
   - ![image-20201216132152262](images/firefox_tfyUFSzNms.png)
   - N is the number of the points in the array, $$a_{eq}$$   is the effective radius of each point.
- We only require the geometry of the target ($$\mathbf{r}_j$$ ) and the dipole polarizations $$\alpha_j$$ where j is the dipole

# Other Methods

- Numerically approximate the integrals for Maxwell's equations
  - Hard to correct for O([$$(kd)^2$$]) corrections where d is the dipole spacing and k is $$\omega / c$$ [1]
  - however methods are equivalent for low $$kd$$ 




# References
[1] Discrete-dipole approximation for scattering calculations", B. T. Draine and P. J. Flatau, J. Opt. Soc. Am. A, Vol. 11, No. 4, 1491, (April 1994)

[2] Draine, B. T. (1988). The discrete-dipole approximation and its application to interstellar graphite grains. The Astrophysical Journal, 333, 848. doi:10.1086/166795 