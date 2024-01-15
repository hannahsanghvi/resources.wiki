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

### Alternative in python

```python
# -*- coding: utf-8 -*-
"""
Created on Fri May 27 09:30:13 2022

@author: theor
"""
import pickle
import arviz as az
import numpy as np
import xarray as xr
import pandas as pd
from scipy.special import expit

run_name = "MSOA_male_nested_as_at"
with open("G://Small Area Methodology 2/OUT/" + run_name + ".pkl", "rb") as f:
    samples = pickle.load(f)

samples = az.from_dict(samples)

#samples = az.from_dict(dict(zip(samples.keys(), [val[None, :] for val in samples.values()])))

#samples_thin = samples.sel(draw=slice(0, None, 4)) # burn in

az.plot_trace(
    samples,
    var_names=["sigma"],
    filter_vars="regex"
)


summary = az.summary(
    samples,
    round_to=2,
    var_names=["sigma", "alpha_age", "beta_age"],
    filter_vars="regex"
)

print(summary["r_hat"].max())

def calculate_mx(idata):
	N_t = idata.posterior.xi.xi_dim_0.max().values
	
	alpha_age = np.cumsum(idata.posterior.alpha_age_drift.to_numpy(), axis=-3)
	gamma = np.pad(np.cumsum(idata.posterior.gamma_drift, -1), [(0, 0), (0, 0), (0, 0), (0, 0), (1, 0)])
	beta_s3_cum = np.expand_dims(idata.posterior.beta_s3.to_numpy() * np.arange(N_t), -3)
	alpha_s3 = np.expand_dims(idata.posterior.alpha_s3.to_numpy(), -3)
	xi = idata.posterior.xi.to_numpy()
	
	print(alpha_age.shape)
	print(gamma.shape)
	print(beta_s3_cum.shape)
	print(alpha_s3.shape)
	print(xi.shape)
	
	latent_rate = alpha_s3 + alpha_age + beta_s3_cum + xi + gamma
	return expit(latent_rate)

latent_rate = calculate_mx(samples)
latent_rate = latent_rate.reshape(-1, *latent_rate.shape[-3:])

mortality = pd.read_csv("G://Small Area Methodology 2/Mortality/mortality_eng_ac_MSOA_corrected.csv")

samples = xr.DataArray(
	latent_rate,
	coords = {
		"sample": np.arange(1000),
		"age": mortality["age_group"].unique(),
		"MSOA": mortality["MSOA2011"].unique(),
		"year": np.arange(2002, 2019 + 1)
	},
	dims=["sample", "age", "MSOA", "year"]
)

rate_diff = np.genfromtxt("G:/Small Area Methodology 2/Mortality/grenfell_rate_difference_MSOA_E02000581_2017_male.txt")

samples.loc[:,:,"E02000581",2017] += rate_diff

samples.to_netcdf("G://Small Area Methodology 2/output/" + run_name + ".nc")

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