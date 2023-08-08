Source reconstruction in Magnetoencephalography (MEG) is a computational technique used to estimate the underlying neural activity in the brain from recorded magnetic field measurements. 

Techniques for Source Reconstruction in MEG

**1. Dipole Modeling**
Dipole modeling is a simple and widely-used technique for source reconstruction. It assumes that the measured MEG signals can be approximated by a set of current dipoles located in the brain. The goal is to find the location, orientation, and strength of these dipoles that best explain the measured magnetic field data.

**2. Minimum Norm Estimation (MNE)**
MNE is a method that aims to find the distribution of neural currents that minimizes the norm of the estimated source activity while satisfying the measured MEG data. This technique takes into account the spatial distribution of sources and provides a solution in terms of source strength at different locations on the cortical surface.

**3. Beamforming**
Beamforming is a spatial filtering technique used in source reconstruction. It focuses on enhancing the signal from a specific location while suppressing interference from other areas. Beamforming methods can provide both single-source and multiple-source reconstructions, making them useful for studying localized and distributed brain activity.

**4. Distributed Source Localization**
Distributed source localization methods aim to estimate the neural activity at a large number of locations across the brain's surface. These methods use anatomical and functional information to constrain the solution and provide a more accurate representation of the underlying neural sources.