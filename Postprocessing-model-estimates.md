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

save_rds(
  # optionally transform back to outcome space
  plogis(latent_rate),
  "output/model_age_time_interaction_rate.rds"
)
```

## Calculating health outcomes

Often, we don't present age-specific rates, and instead want to collapse over the age dimension.

Examples for life expectancy, probability of dying, age-standardised death rates