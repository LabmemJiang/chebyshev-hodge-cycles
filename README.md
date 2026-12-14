# Algebraic cycles from Chebyshev sections and Hodge classes on powers of hypersurfaces

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/chebyshev-hodge-cycles)

For a smooth even-dimensional hypersurface with a fixed nodal Chebyshev section, explicit complete intersections span the primitive cohomology supported on the section. The paper identifies all middle Hodge classes for very general complex parameters and for a density-one set of integral parameters.

If the varying summand has rank $v$, the result on powers covers $1\le m<v$. At $m=v$ an additional determinant line appears in the invariant space. The septic fourfold example has full middle Hodge rank 25 on the indicated parameters and the result on powers extends through 6,641 factors.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
