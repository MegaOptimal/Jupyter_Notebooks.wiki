# Numericalsgps package on SageMath
## What is **Numericalsgps**?

NumericalSgps is a GAP package for computing with Numerical Semigroups (and Affine Semigroups), made by [Manuel Delgado](http://www.fc.up.pt/cmup/mdelgado/), [Pedro García-Sánchez](http://www.ugr.es/~pedro) and José Morais. You can check its capabilities on [this link](https://gap-packages.github.io/numericalsgps/).

## Why do I need it?

These notebooks use it.

## If it's a GAP package, shouldn't it come already with my SageMath installation?

Well, in theory, *it should*. However, in all of my SageMath installations so far (both on Linux OSs and Windows through WSL), it doesn't come with it. I must guess it's because SageMath generates a minimal version of GAP for simplicity. And SageMath's **gap_packages** spkg doesn't bring it either, so we have to install it ourselves.

## Installation
This guide supposes you have already installed SageMath. Now, since the Numericalsgps package consists only of GAP code, we refer to the [GAP manual](https://www.gap-system.org/Manuals/doc/ref/chap76.html#X82473E4B8756C6CD) instructions, as follows:

1. Open SageMath on your console.
    ```console
    foo@bar:~$ sage
    #A small introduction window shows up on console.
    sage:
    ```
2. Within SageMath, open GAP.
    ```Sage
    sage: gap.console()
    #Another small introduction to GAP, with version, loaded packages, etc.
    gap>
    ```
3. Now, we check all the relevant root directories for GAP.
    ```GAP
    gap> GAPInfo.RootPaths;
    [ "/home/USERNAME/.gap/", "/usr/lib/gap/", "/usr/share/gap/" ]
    ```
    If you installed SageMath using [this guide](http://cientic.uis.edu.co/grupobioquimicateorica/wp-content/uploads/2022/05/Installation_of_Sage_in_WSL.pdf), your output may look like this:
    ```GAP
    gap> GAPInfo.RootPaths;
    [ "/home/USERNAME/.gap/", "/home/USERNAME/mambaforge/envs/sage/lib/gap/", "/home/USERNAME/mambaforge/envs/sage/share/gap/" ]
    ```
    On both cases, we're only interested on the last directory.

4. Download the latest version of the [**numericalsgps**](https://github.com/gap-packages/numericalsgps/releases/download/v1.3.1/NumericalSgps-1.3.1.tar.gz) package.

5. Move the tar ball to your `.../share/gap/pkg/` directory

6. Unzip it.

7. Close both GAP and SageMath.

8. To test if you have installed it successfully, open SageMath and type either:
    ```Sage
    sage: gap.eval('LoadPackage("numericalsgps")')
    'true'
    #Equivalent command
    sage: libgap.LoadPackage("numericalsgps")
    true
    ```