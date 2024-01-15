When we get death rates, we want to convert them into usable quantities (e.g. probability of dying, life expectancy).

## Extracting rates

The first step is to extract the model quantities to recreate the death rate.
There are two ways of doing this:

1. Monitor the rates in the model using `numpyro.Deterministic("rates", latent_rate)`, which is expensive and memory intensive but fine for small models.
2. Remake the latent rates from the variables. An example is below. The basic idea is to get the data into an array in `R`, which makes it easy to calculate summary statistics along different axes using `apply`. Note, for really large model outputs, you might want to consider only the variables required for the paper (e.g., just the first and last year).

```R
library(RNetCDF)
library(tidyverse)

nc <- open.nc("output/model_age_time_interaction_samples.nc")

vars <- c("slope", "age_drift", "age_time_drift")

N_t <- 31
time <- 1990:2020
N_age <- 18
ages <- seq(0, 85, 5)
N_draws <- 500
N_chains <- 2

posterior <- list()
for (var in vars) {
    # dim(var.get.nc(nc, var)) = (..., draws, chains)
    posterior[[var]] <- var.get.nc(nc, var)
    print(dim(var.get.nc(nc, var)))
}

# relevant line from the file
# latent_rate = slope_cum + age_effect + age_time_effect
posterior$age_effect <- apply(X = posterior$age_drift, MARGIN = c(2, 3), FUN = cumsum)
posterior$age_time_effect <- apply(X = posterior$age_time_drift, MARGIN = c(2, 3, 4), FUN = cumsum)

latent_rate <- array(
  data = NA,
  dim = c(N_age, N_t, N_draws, N_chains),
  dimnames = list(
    ages,
    time,
    1:N_draws,
    1:N_chains
  )
)

for (a in 1:N_age) {
  # first year
  latent_rate[a, 1, , ] <- posterior$age_effect[a, , ]
  # all other years
  for (t in 2:N_t) {
    latent_rate[a, t, , ] <- posterior$slope * (t - 1) + posterior$age_time_effect[t-1, a, , ]
  }
}

write_rds(
  # optionally transform back to outcome space
  plogis(latent_rate),
  "output/model_age_time_interaction_rate.rds"
)
```

If you are more comfortable in python, you can also do the exact same steps

```python
import pickle
import arviz as az
import numpy as np
import xarray as xr
import pandas as pd
from scipy.special import expit

samples = xr.open_dataset("output/model_age_time_interaction_samples.nc"")

# check convergence
summary = az.summary(
    samples,
    round_to=2,
    var_names=["sigma_rw_age", "sigma_rw_age_time", "slope", "age_drift", "age_time_drift"],
    filter_vars="regex"
)
print(summary["r_hat"].max())

def calculate_mx(idata):
    N_t = idata.posterior.age_time_drift.age_time_drift_dim_0.max().values
    slope_cum = idata.posterior.slope.to_numpy() * np.arange(N_t)
    age_effect = np.cumsum(idata.posterior.age_drift.to_numpy(), axis=-2)
    age_time_effect = np.pad(np.cumsum(idata.posterior.age_time_drift, -1), [(0, 0), (1, 0)])
	
    latent_rate = slope_cum + age_effect + age_time_effect
    return expit(latent_rate)

latent_rate = calculate_mx(samples)
latent_rate = latent_rate.reshape(-1, *latent_rate.shape[-2:]) # stack draws and chains on top of each other

samples = xr.DataArray(
	latent_rate,
	coords = {
		"sample": np.arange(1000),
		"age": np.arange(0, 85 + 1, 5),
		"year": np.arange(1990, 2020 + 1)
	},
	dims=["sample", "age", "time"]
)

samples.to_netcdf("output/model_age_time_interaction_rate.nc")
```

## Calculating health outcomes

Often, we don't present age-specific rates, and instead want to collapse over the age dimension.


```R
args <- lst(
  region = "LAD",
  sex = "female",
  model = "car_as_at"
)

nc <- tidync(
  here(
    "data",
    "death_rates",
    str_c(args$region, "_", args$sex, "_", args$model, "_cancers.nc")
  )
)

death_rates <- nc |> hyper_array(force = TRUE)
death_rates <- death_rates$`__xarray_dataarray_variable__`
death_rates <- abind(death_rates, apply(death_rates, MARGIN = c(1, 2, 3, 4), FUN = sum), along = 5)

system.time(
  death_rates <- future_apply(
    X = death_rates,
    MARGIN = c(1, 2, 4, 5),
    FUN = nqx,
    age = hyper_transforms(nc)$age$age,
    ax = rep(NA, length(hyper_transforms(nc)$age$age)),
    n = 80,
    x = 0
  )
)

dimnames(death_rates) <- list(
  year = hyper_transforms(nc)$year$year,
  LAD = hyper_transforms(nc)$LAD$LAD,
  sample = hyper_transforms(nc)$sample$index,
  cause = c(hyper_transforms(nc)$cause$cause, "All cancers")
)

write_rds(
  death_rates,
  here("data", "life_table", str_c(args$region, "_", args$sex, "_", args$model, "_cancers_80q0.rds")),
)
```

Examples for life expectancy, probability of dying, age-standardised death rates

Often time intensive. Parallelise