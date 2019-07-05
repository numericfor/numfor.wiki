# Structure of the library
## Contents (tentative)

 1. Some light framework to work with strings, similar to Python strings (though much more restricted)
 2. Input/Output of arrays (1D, 2D, nD)
 3. Grids generation (linspace, logspace, ...)
 4. Histograms generation
 5. Random
 6. Interpolation
 7. Fitting of data
 8. Integration (quadrature)
 9. ODE resolution
 1. Lineal algebra 
 2. FFT

There are other areas that are important, and in the **Scipy** ecosystem are not in `Numpy` but in `Scipy`. I am not sure that we should keep them also separated. Possibly would be a good idea to keep all the basic stuff in one package.

 12. Special functions
 12. Constants
 13. Splines

## Installation structure (tentative)

Installation of the library could be in a tree similar to the one used by `C`, or gfortran in linux. 
Maybe some tree-like structure, retaining information on the compiler. For instance if we use the gfortran-9.x compiler, the library would go to:

``` bash
    <prefix>/lib/gfortran-9
```

The library file would be in:
``` bash
    <prefix>/lib/gfortran-9/libnumfor.a
```
and all "module" files (*.mod) would be located in:
``` bash
    <prefix>/lib/gfortran-9/finclude/numfor/
```
This is similar to the structure that gfortran uses in my linux box.

If the user is installing locally, `prefix` could be the default location, en linux (`.local/`). If the installation is made system-wide possibly should go to  `/usr/local/` or  `/opt/`.
