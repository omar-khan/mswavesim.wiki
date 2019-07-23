# Introduction

Magnetostatic Wave Sim (MS-Wave-Sim / mswavesim) is a collection of Matlab based functions which can be used to analyse propagation behaviour of Magnetostatic surface waves in laterally confined thin-films. The waves can be excited using microwave antennas. 

The code in its current form has been adapted for the case of a uniform ground state (See Rahim, 2016). For help in configuring the code for additional cases, please feel free to contact us. 

## Project Team

The coding activity is carried out under the project titled _Dynamic Nano-Magnetization Dynamics Control for Applications in Information and Communication Technologies (**DyNanoMag**)_, funded by Italian Ministry of Education, University, and Research (MIUR), Grant No: 2010ECA8P3.

Principal Developers are affiliated to various universities in Italy and Pakistan, and comprise of:

* Prof. Carlo Stefano Ragusa, Current: Department of Energy, Politecnico di Torino, Italy
* Dr. Arbab Rahim, Current: Dept. of Electrical Engineering, GIKI Institute, Swabi, Pakistan
* Dr. Omar Usman Khan, Current: Dept. of Comp. Science, FAST-National University, Peshawar, Pakistan

# Features

* Compute Demagnetizing Tensors (Self/Mutual)
* Compute Current Tensors
* Deals with Critical Frequencies
* Compute Impedance Numerically with/without ground states
* Spectral Visualization
* Computation of Exchange Field
* Computation of Demagnetizing Field
* Compute Applied Field due to Current Carrying Source
* Options for tuning thin-film geometry, thin-film material, and waveguide parameters

# How to Use

The code takes as input various configuration parameters specified in the config.m file. You would need to run engine.m file in order to start the simulator. 

# How to Cite

Rahim, A., Ragusa, C., & Khan, O. (2016). Computation of two-port parameters in Magnonic Devices through Circuit-Field Coupling. IEEE Transactions on Magnetics, 53(4), 1-4.
