These dimensionality reduction methods reduce to (sequential) projection pursuit where we try to maximize the following objectives over the unit vectors $\mathbf{w}$ and $\mathbf{v}$. $\mathbf{X}$ and $\mathbf{Y}$ are matrices of data (where rows correspond to samples).

|name | objective function| alternate form|
|---|:---:|:---:|
| PLS | $\text{Cov}^2(\mathbf{\color{teal} Xw}, \mathbf{\color{orange} Yv}) $ | $\text{Var}(\mathbf{\color{teal} Xw}) \cdot \text{Corr}^2(\mathbf{\color{teal} Xw}, \mathbf{\color{orange}Yv}) \cdot \text{Var}(\mathbf{\color{orange}Yv})$  |
| CCA | $\text{Corr}^2(\mathbf{\color{teal} Xw}, \mathbf{\color{orange}Yv}) $ | $\cancel{\text{Var}(\mathbf{\color{teal} Xw})} \cdot \text{Corr}^2(\mathbf{\color{teal}Xw}, \mathbf{\color{orange}Yv}) \cdot \cancel{\text{Var}(\mathbf{\color{orange}Yv})}$ |
| RRR | $\text{Cov}^2(\mathbf{\color{teal} Xw}, \mathbf{\color{orange}Yv}) \cdot \text{Var}(\mathbf{\color{orange}Yv}) $ | $\cancel{ \text{Var}(\mathbf{ \color{teal} Xw}) } \cdot \text{Corr}^2(\mathbf{\color{teal} Xw}, \mathbf{\color{orange}Yv}) \cdot \text{Var}(\mathbf{\color{orange}Yv})$  |
| PCA | $\text{Var}(\mathbf{ \color{teal} Xw})$| $\text{Var}( \mathbf{\color{teal}Xw}) \cdot \cancel{\text{Corr}^2(\mathbf{ \color{teal}Xw}, \mathbf{ \color{orange}Yv})} \cdot \cancel{\text{Var}(\mathbf{\color{orange} Yv})}$ |
| ICA | $\text{Non-Normal}(\mathbf{Xv})$ |   |

I got this table from [this](https://stats.stackexchange.com/a/206883) stackoverflow post, and there's a great table comparison [at the end of this book chapter](https://www.ofai.at/~roman.rosipal/Papers/eig_book04.pdf?#page=36) [1]. 


[1]: De Bie, Tij, et al. Eigenproblems in pattern recognition. https://doi.org/10.1007/3-540-28247-5_5