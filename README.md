# A linear programming approach to finite copula interpolation

Mathematica notebooks accompanying the paper by **Matjaž Omladič, Martin Vuk and Aljaž Zalar**. The numbering follows the revised manuscript.

The examples address two questions. Can the prescribed data be interpolated by a copula? If interpolation fails, can we exhibit a combination of elementary cells that proves infeasibility?

## Run an example

Download any one of the three notebooks below, open it in Wolfram Mathematica and select **Evaluation → Evaluate Notebook**. Each notebook includes its own definitions in the first, collapsed section. No additional packages or data files are needed. The input cells use exact integers and fractions. Each check prints `PASS` or reports the expected and computed values.

| Notebook | Manuscript | Main computation |
| --- | --- | --- |
| [Example-Section-4.nb](Example-Section-4.nb) | Examples 4.1, 4.5 and 4.6, Proposition 4.7 | Construct the bivariate incidence matrix, enumerate the sign-polytope vertices, and recover the unique discrete interpolant. |
| [Example-4-8.nb](Example-4-8.nb) | Example 4.8 | Verify all 27 individual inequalities and construct the eight-cell certificate of infeasibility. |
| [Example-Section-5.nb](Example-Section-5.nb) | Remark 2.3, Theorem 5.2 and Remark 5.3 | Check the counterexample for $k=1$ and compare $k=2$ with $k=3$ on the data of Example 4.8. |

## Results to compare with the paper

### Bivariate interpolation

Nodes and cells are ordered lexicographically, with the last coordinate varying fastest. The matrix $H_E$ has 9 rows and 16 columns. The three subdivisions of the simplex give the following counts.

| Nodes used for the sign conditions | Distinct vertices |
| --- | ---: |
| All 16 nodes | 159 |
| Interior nodes 6, 7, 10 and 11 | 35 |
| Positive-width nodes 7 and 11 | 18 |

The notebook inserts the sign hyperplanes successively and intersects them with crossing edges. It also reproduces the 18 vertices independently by the support enumeration in Section 4.3, item 5. They consist of nine unit vectors, seven midpoints and two triangle barycentres. The minimum of $\Phi_E$ is zero, attained among these vertices at $\mathbf e_1$, $\mathbf e_5$ and $\mathbf e_7$.

Neither envelope is a discrete copula. Both assign volume $-1/12$ to the central cell. Nonnegativity of that cell forces $c_7=1/6$ and $c_{11}=1/2$, and the notebook checks all nine volumes of the resulting discrete copula.

### Three prescribed zeros

Set $a=1/2$ and $b=7/8$. Prescribe zero at $(a,a,b)$, $(a,b,a)$ and $(b,a,a)$. All 27 elementary cells satisfy the individual inequalities. For the eight cells forming $[a,1]^3$, the sum of their individual maxima is $21/8$, whereas $L(R)=-1/8$. The difference arises because the shared nodes must have consistent values. The code sums the signed multiplicities **before** evaluating the envelope bounds.

### Supplementary calculations

The normalized objective in Proposition 4.7 uses cell weights that sum to one. The eight-cell certificate therefore gives $-1/64$ after normalization. The notebook also exhibits a four-cell certificate on $[a,1]^2\times[a,b]$ and an admissible vector of node values proving the matching lower bound. Together they give the exact optimum $-1/32$.

For the same three points, the Section 5 notebook uses all choices of active coordinates and fixed grid levels. The lower envelope $W_3$ gives a 2-increasing interpolant, although no trivariate copula interpolates the data.

| $k$ | Size of the incidence matrix | Normalized minimum | Interpolation |
| ---: | ---: | ---: | --- |
| 2 | $108\times64$ | $0$ | Feasible |
| 3 | $27\times64$ | $-1/32$ | Infeasible |

## Wolfram Language source

The [src](src) directory contains the plain-text versions of the calculations. [Common.wl](src/Common.wl) defines the grid, incidence matrices, extremal envelopes, support function and the linear program (4.33). Each script loads this file relative to its own location. With WolframScript installed, run the following commands from the repository root.

```sh
wolframscript -file src/Example-Section-4.wl
wolframscript -file src/Example-4-8.wl
wolframscript -file src/Example-Section-5.wl
```

The [archive](archive) directory preserves the two original notebooks. Their section numbering and computations correspond to an earlier version of the paper.
