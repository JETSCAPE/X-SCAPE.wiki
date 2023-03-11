**Frequently Asked Questions (FAQ)**
**When I run JETSCAPE with the sample hydro files (examples/get_hydroSample.sh), I encounter a non-fatal error related to HDF5 when executing -- is that a problem?**

```
HDF5-DIAG: Error detected in HDF5 (1.10.0-patch1) thread 140376600771392:
  #000: ../../../src/H5Adeprec.c line 195 in H5Aopen_name(): can't open attribute: 'npart'
    major: Attribute
...
```

This is a trivial error that does not affect the physics (it is inherent issue with the event-averaged hydro samples -- but has no effect on the output).