## Simulating mortality data

It's useful to be able to check your model against simulated data for 2 reasons:

1. Deaths are identifiable and cannot be shared around
2. We want to check that our model can recover the parameters from our simulation

Below is some example `R` code on how to simulate deaths for a single county with variation over age and time.
```R
library(tidyverse)

set.seed(1)

years <- 1990:2020
populations <- list()
for (y in years) {
  print(y)
  population <- read_csv(str_c("https://raw.githubusercontent.com/rmp15/cdc_population_monthly_infer/main/output/population_processed/5_year_age_groups/vintage_2020/pop_monthly_5_year_age_groups_", y, ".csv")) |>
    filter(month == 6) # true midyear population (June) only
  
  populations[[str_c(y)]] <- population
}
populations <- bind_rows(populations)

# for simplicity, take only one sex and only one county
# Let's choose LA county ()
# (national would not be sparse enough)
populations <- populations |>
  filter(sex == 1) |>
  filter(fips == "36047")

# age terms taken (roughly) from UK study (Bennett et al. 2015)
age_effect <- tibble(
  age = unique(population$age),
  age_effect = -5.5 + c(-1.0,-3,-2.9,-1.8,-1.7,-1.7,-1.6,-1.4,-.8,-.2,.3,1.0,1.5,1.9,2.4,2.8,3.4,3.8)
)

# overall downwards slope + iid for each year
time_effect <- tibble(
  year = years,
  time_effect = -0.02 * (seq_along(years) - mean(seq_along(years))) + rnorm(length(years)) * 0.01
)
# iid age-time noise
age_time_effect <- expand_grid(
  age = unique(population$age),
  year = years
)
age_time_effect$age_time_effect <- rnorm(dim(age_time_effect)[1]) * 0.005

populations <- populations |>
  left_join(age_effect) |>
  left_join(time_effect) |>
  left_join(age_time_effect) |>
  # expit to get death rate
  mutate(death_rate = inv.logit(age_effect + time_effect + age_time_effect))

# simulate binomial death rate
populations$deaths <-  rbinom(n = populations$pop, size = populations$pop, prob = populations$death_rate)

populations <- populations |>
  select(-age_effect, -time_effect, -age_time_effect, -death_rate)

write_csv(populations, "simulated_deaths.csv")
```