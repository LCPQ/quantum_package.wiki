It is possible to run excited states calculations with the quantum package.
To do this, set the `n_states` variable in the `Determinants` section to the
number of requested states. 
The selection criterion will be the maximum of the selection criteria for each state.

To produce state-average natural orbitals, run 

```
qp_run save_natorb file.ezfio
```

The MOs will be replaced, so the two-electron integrals and the wave function are invalidated as well.


