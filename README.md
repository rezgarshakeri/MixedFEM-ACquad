# MixedFEM-ACquad

Mixed finite elements for the 2D Darcy problem on general quadrilaterals, in Julia. The notebook [Darcy-AC-BDM.ipynb](Darcy-AC-BDM.ipynb) compares two lowest-order $H(div)$ elements, each with 8 velocity dofs (2 per edge) and a constant pressure per element:

- **AC**: the element of Arbogast and Correa [1]. Linear polynomials are defined directly on the physical element; only the two supplemental functions are mapped by the Piola transform.
- **BDM**: the classical $BDM_1$ element, defined on the reference square and mapped entirely by the Piola transform.

## Result

AC keeps second-order velocity on every mesh tested. BDM loses an order on the random (unstructured) mesh.

Order of convergence in the $L^2$ norm between the two finest meshes (32x32 and 64x64):

| mesh | AC velocity | BDM velocity | AC pressure | BDM pressure |
|---|---|---|---|---|
| uniform | 2.00 | 2.00 | 1.00 | 1.00 |
| nonuniform (smoothly distorted) | 2.01 | 2.01 | 1.01 | 1.01 |
| random | 1.99 | **1.05** | 1.00 | 1.00 |

On the random mesh the BDM velocity order falls gradually with refinement (1.39, 1.16, 1.05 for n = 16, 32, 64), so coarse meshes alone can hide the problem.

**Why:** the Piola transform of a bilinear map does not reproduce linear vector fields unless the element is a parallelogram. Under refinement of a smoothly distorted mesh the elements approach parallelograms and BDM recovers second order. On the random mesh they do not, and only first order is left. The notebook gives the derivation, a numerical check on single elements, and plots of the AC and BDM shape functions on a distorted element.

## Run

With Julia and [IJulia](https://github.com/JuliaLang/IJulia.jl) installed, install the dependencies from the repository folder:

```
julia --project=. -e 'using Pkg; Pkg.instantiate()'
```

Then open `Darcy-AC-BDM.ipynb` in Jupyter and run all cells. The convergence study takes about a minute or two. To try other meshes, change `meshes` in the *Plot Mesh* section; the options are `"uniform"`, `"nonuniform"`, `"stretched"` and `"random"`.

## References

1. T. Arbogast and M. R. Correa, *Two families of H(div) mixed finite elements on quadrilaterals of minimal dimension*, SIAM J. Numer. Anal. 54 (2016).
2. D. N. Arnold, D. Boffi and R. S. Falk, *Quadrilateral H(div) finite elements*, SIAM J. Numer. Anal. 42 (2005).
