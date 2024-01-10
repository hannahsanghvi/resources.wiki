## numpyro model

### Age effect

RW

### Spatial effects

RW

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
