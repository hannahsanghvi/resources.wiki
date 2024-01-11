## numpyro model

This page provides guidance for the models in `bayesian-envhealth-models` [repo](https://github.com/sparklabnyc/bayesian-envhealth-models/blob/main/src/bayesian_envhealth_models/models.py).

### Likelihoods

Binomial

Poisson

### Age effects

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

For annual data, we would consider linear slopes for trends ($\beta t$) and random walk priors (as above for age) for 
Seasonality is more complicated but there are [examples in the numpyro documentation](https://num.pyro.ai/en/stable/tutorials/time_series_forecasting.html).

### Interactions

[Space-time interactions](https://onlinelibrary.wiley.com/doi/10.1002/1097-0258%2820000915/30%2919%3A17/18%3C2555%3A%3AAID-SIM587%3E3.0.CO%3B2-%23) (for example, although could be age-time or race-time) could range from fully independent, to each spatial unit having independent temporal patterns, to inseparable space-time variation where interactions borrow strength across neighbouring spatial units and neighbouring time periods.
The most common types are fully independent (Type I) and each spatial unit having independent temporal patterns (type II).

A type I interaction is specified as 

```python
with age_plate, space_plate:
    age_space_interaction = numpyro.sample("age_space_interaction", dist.Normal(0, sigma_age_space))
```

A type II interaction where the temporal effects are separate random walks for each age group can be adapted from the random walk implementation above

```python
with age_plate, time_plate:
    # two plates make `age_time_drift` a 2d array with size `(N_age, N_t - 1)`
    age_time_drift = numpyro.sample(
        "age_time_drift", dist.Normal(0, sigma_rw_age_time)
    )
    # we pad the array with a 0 for identifiability
    age_time_effect = jnp.pad(jnp.cumsum(age_time_drift, -1), [(0, 0), (1, 0)])
```

### Categorical and linear covariates

e.g. Race

## An example: age-time interaction model

Here is an example of a full model with:

- intercept (first term of random walk over age effect)
- slope over time
- random walk over age effect
- age-specific random walk over time (type II interaction)
- Binomial likelihood

The code below is annotated to explain how each effect is built up.

```python
def model_age_time_interaction(age_id, time_id, population, deaths):
    N = len(population)
    N_age = len(np.unique(age_id))
    N_t = len(np.unique(time_id))

    # plates
    age_plate = numpyro.plate("age_groups", size=N_age, dim=-2)
    time_plate = numpyro.plate("time", size=(N_t - 1), dim=-1)

    # hyperparameters
    slope = numpyro.sample("slope", dist.Normal(loc=0.0, scale=1.0))
    sigma_rw_age = numpyro.sample("sigma_rw_age", dist.HalfNormal(1.0))
    sigma_rw_age_time = numpyro.sample("sigma_rw_age_time", dist.HalfNormal(1.0))

    # slope over time is the same as adding slope at each timestep
    slope_cum = slope * jnp.arange(N_t)

    # random walk over age
    with age_plate:
        age_drift_scale = jnp.pad(
            jnp.broadcast_to(sigma_rw_age, N_age - 1),
            (1, 0),
            constant_values=10.0,  # pad so first term is the intercept, prior N(0, 10)
        )[:, jnp.newaxis]
        age_drift = numpyro.sample("age_drift", dist.Normal(0, age_drift_scale))
        age_effect = jnp.cumsum(age_drift, -2)

    # age-time random walk (type II) interaction
    with age_plate, time_plate:
        age_time_drift = numpyro.sample(
            "age_time_drift", dist.Normal(0, sigma_rw_age_time)
        )
        age_time_effect = jnp.pad(jnp.cumsum(age_time_drift, -1), [(0, 0), (1, 0)])

    latent_rate = slope_cum + age_effect + age_time_effect

    # likelihood
    with numpyro.plate("N", size=N):
        mu_logit = latent_rate[age_id, time_id]
        numpyro.sample(
            "deaths",
            dist.Binomial(total_count=population, logits=mu_logit),
            obs=deaths,
        )
```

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
