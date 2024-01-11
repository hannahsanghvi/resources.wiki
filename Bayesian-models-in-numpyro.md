## numpyro model

### Age effect

We want to enforce similarity over adjacent age groups.
One way of doing this is with random walk priors $A_a \sim \mathcal{N}(A_{a-1}, \sigma_A^2)$.
In numpyro, these are specified as follows.

```python
# use a plate to create 1d array `age_drift` of size `N_age - 1`
with numpyro.plate("age_groups", size=(N_age-1)):
    age_drift = numpyro.sample("age_drift", dist.Normal(0, sigma_age))
    # a random walk is just a cumulative sum of random effects https://observablehq.com/@observablehq/plot-random-walk
    # we pad the array with a 0 for identifiability
    # so the array now has length `N_age` (`[0, ...]`)
    # and the effect for the first age group is 0
    age_effect = jnp.pad(jnp.cumsum(age_drift, -1), (1, 0))
```

### Spatial effects

In small-area studies, it is common to smooth data using models with explicit spatial dependence, which are designed to give more weight to nearby areas than those further away.
There are three main categories for modelling spatial effects.
First, we can treat space as a continuous surface using Gaussian processes or splines.
Second, we can use areal models, which make use of the spatial neighbourhood structure of the units.
Third, we can build models that exploit a nested hierarchy of geographical units, for example between state, county and census tract in the US.
Each of these methods rely on assumptions which may make them more or less appropriate in different applications.

Here, we will focus on areal models, which are the most common in disease mapping studies.
A more popular prior is the conditional autoregressive (CAR) prior, also known as a Gaussian Markov random field (GMRF).
These form a joint distribution where the covariance is usually defined instead in terms of the precision matrix
$\mathbf{P} = \pmb{\Sigma}^{-1} = \tau(\mathbf{D} - \rho \mathbf{A}),$
where $\tau$ controls the overall precision of the effects, $\mathbf{A}$ is the spatial adjacency matrix formed by the small areas, $\mathbf{D}$ is a diagonal matrix with entries equal to the number of neighbours for each spatial unit, and the autocorrelation parameter $\rho$ describes the amount of correlation.
This can be seen as tuning the degree of spatial dependence, where $\rho = 0$ implies independence between areas, and $\rho = 1$ full dependence.
The case with $\rho = 1$ is called the intrinsic conditional autoregressive (ICAR) model.

The ICAR prior is specified as

```python
spatial_effect_raw = numpyro.sample(
    "spatial_effect_raw",
    dist.CAR(
        loc=0.0,
        # effectively ICAR – there are mathematical reasons it cannot be 1.0
        correlation=0.99,
        conditional_precision=1.0,
        # `adj` is a matrix of 1s and 0s specifying the neighbourhood adjacency
        adj_matrix=adj,
        is_sparse=True,
    ),
)
spatial_effect = spatial_scale * spatial_effect_raw
```

### Temporal effects

Slopes, RW

### Interactions

Type I, type II

### Covariates

e.g. Race

## An example: age-time interaction model

## Further reading

### Bigger examples

For an example with age-space-time see the [numpyro docs](https://num.pyro.ai/en/stable/examples/mortality.html)

For a more advance example with ICAR, see the [ICAR](https://github.com/theorashid/mortality-statsmodel/blob/master/mortality_statsmodel/car.py) and [nested](https://github.com/theorashid/mortality-statsmodel/blob/master/mortality_statsmodel/nested.py) models.

### Notes on reparam

```python
@numpyro.handlers.reparam(
    config={
        k: LocScaleReparam(0)
        for k in [
            "age_drift",
            "age_time_drift",
        ]
    }
)
def model_age_time_interaction(
    age_id: Int[Array, "data"],
    time_id: Int[Array, "data"],
    population: Int[Array, "data"],
    deaths: Optional[Int[Array, "data"]] = None,
) -> None:
```

### Notes on typing

Type Hints. Static type checking

Python is a dynamically typed language.


```python
@jaxtyped(typechecker=beartype)
def model_age_time_interaction(
    age_id: Int[Array, "data"],
    time_id: Int[Array, "data"],
    population: Int[Array, "data"],
    deaths: Optional[Int[Array, "data"]] = None,
) -> None:
```

```python
def model_age_time_interaction(age_id, time_id, population, deaths=None)
```

but there is nothing to stop the user passing `age_id="r", population=True, deaths=12.34), which of course makes no sense.

Without `beartype`, these are just hints and python will let it happen.
With `beartype`, these are now checked.
`jaxtyping` makes sure all the dimensions of the input arrays match, "data" in this case.

## Preprocessing the data

Although `csv` files are human-readable, when the dataset gets large the most efficient way of holding data are in binary files.
Also, when dealing with multiple causes of death, the population column often contains repeat data, and we might only want to hold one version of this.

Below is a code snippet to convert the `csv` to the required `npy` binary files for loading into the modelling framework.

```python
import pandas as pd
import numpy as np

# Read the CSV file into a pandas DataFrame
df = pd.read_csv('simulated_deaths.csv')

# convert columns into indicator variables for hierarchical model
df = df.assign(
    year_id = lambda x: x.year.astype("category").cat.codes,
    age_id = lambda x: x.age.astype("category").cat.codes
)

# Save each column as an array using np.save()
for column in df.columns:
    np.save(f'{column}.npy', df[column].values)
```
