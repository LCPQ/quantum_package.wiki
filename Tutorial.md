In this tutorial, we will run a CIPSI calculation on the HCN molecule in two basis sets. Before using the quantum package, you need to load the needed environment variables by sourcing the ``$QP_ROOT/quantum_package.rc`` file.
For example::

`source $HOME/quantum_package/quantum_package.rc`


## Ensure all required binaries are compiled

This command will compile everything and install the `Hartree-Fock` and `Full-CI` module

```
  cd $QP_ROOT
  qp_module.py install Full_CI_ZMQ
  ninja
```
# Create the EZFIO input file

The EZFIO is a hierarchical data format which uses the hierarchy of the file system to organize the data. The EZFIO file is a database which will contain the input and output data. To access the data in the EZFIO file, you can use the provided API, or tools such as `qp_edit`, or even look at the files present in the directories.

First, create an `xyz` file containing the coordinates of the molecule. The file ``hcn.xyz`` contains:

```
 3
 HCN molecule
 C    0.0    0.0    0.0
 H    0.0    0.0    1.064
 N    0.0    0.0    -1.156
```

Now, this `xyz` file is used to generate an `EZFIO` input directory using the ``qp_create_ezfio_from_xyz`` command. The main options of that command are

```
  -b string      Name of basis set.
  [-c int]       Total charge of the molecule. Default is 0.
  [-d float]     Add dummy atoms. x * (covalent radii of the atoms)
  [-m int]       Spin multiplicity (2S+1) of the molecule. Default is 1.
  [-o file]      Name of the created EZFIO file.
  [-p string]    Using pseudopotentials
```

To generate ``hcn.ezfio`` in the 6-31G basis set, we use::

`qp_create_ezfio_from_xyz -b "6-31G" hcn.xyz`


You can edit interactively the EZFIO file with all the options available for all the binaries installed using the `qp_edit` command.

# Run the SCF and Full-CI calculations

First, create the canonical MOs by running an SCF calculation::
```
  qp_run SCF hcn.ezfio
```
The expected SCF energy is -92.8278567 au.

Now we want to run the Full-CI calculation. Type

```
  qp_run fci_zmq hcn.ezfio
```

By default, this will select the most important 10.000 determinants in the wave-function (this number is set by the `determinants/n_det_max` variable). When this point is reached, the second order perturbative correction is computed (handled by the `do_pt2_end` variable) to generate a really good approximation of the full-ci.

The variational energy should be '-93.043096' and the Full-CI approximation energy should be '-93.051924'.

# Freeze core electrons in the CI

We will enlarge the basis set to `cc-pvdz` and freeze the core orbitals in the CI calculation. 

First create the new EZFIO with the relevant basis-set
`qp_create_ezfio_from_xyz -b "cc-pvdz" hcn.xyz -o hcn_large.ezfio`

Then run the SCF
```
  qp_run SCF hcn_large.ezfio
```
The expected SCF energy is -92.8832967.

We want to run the selected Full-CI calculation in the valence only. For this, we will use the ``qp_set_mo_class`` utility. The options are
```
-act range     Range of active orbitals
-core range    Range of core orbitals
-del range     Range of deleted orbitals
-inact range   Range of inactive orbitals
-virt range    Range of virtual orbitals
```

We set 2 first canonical orbitals as `core` and all the remaining MOs are set as active ::
```
  qp_set_mo_class hcn_large.ezfio -core "[1,2]" -act "[3-35]"
```

or we can do it automatically:
```
  qp_set_frozen_core.py hcn_large.ezfio
```


Then, edit ``hcn_large.ezfio`` to modify the options of the selected Full-CI calculation::
```
  qp_edit hcn_large.ezfio
```

This will open a temporary file enabling the modification of the EZFIO directory. Search for the `Determinants` section, and set the ``n_det_max`` option to 10000::
```
  n_det_max = 10000
```
De-activate the calculation of the PT2-energy::
```
  do_pt2_end = false
```
And run the Full-CI calculation::
```
  qp_run fci_zmq hcn_large.ezfio
```
The expected variational energy is -93.16819314.

From the current wave function, we can generate the corresponding natural orbitals::
```
  qp_run save_natorb hcn_large.ezfio
```
Re-activate the calculation of the PT2-energy using qp_edit::
```
  do_pt2_end = true
```
And run the calculation again. The expected variational energy is -93.176409148 and the energy + the PT2 contribution is -93.194541427.

