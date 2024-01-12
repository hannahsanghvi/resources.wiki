We get death rates and we want to convert them into usable quantities (e.g. probability of dying, life expectancy)


```R
library(ncdf4)

nc <- nc_open("G:/Small Area Methodology 2/numpyro/MSOA_female_nested_as_at.nc")


alpha_s3 <- ncvar_get(nc, "posterior/alpha_s3")
alpha_age_drift <- ncvar_get(nc, "posterior/alpha_age_drift")
beta_s3 <- ncvar_get(nc, "posterior/beta_s3")
xi <- ncvar_get(nc, "posterior/xi")
gamma_drift <- ncvar_get(nc, "posterior/gamma_drift")

alpha_age <- apply(X = alpha_age_drift, MARGIN=c(2,3), FUN=cumsum)
gamma <- apply(X = gamma_drift, MARGIN=c(2,3,4), FUN=cumsum)

# alpha_age = jnp.cumsum(alpha_age_drift, -3)
# beta_s3_cum = jnp.outer(beta_s3, jnp.arange(N_t))[jnp.newaxis, :, :]
# gamma = jnp.pad(jnp.cumsum(gamma_drift, -1), [(0, 0), (0, 0), (1, 0)])
# latent_rate = alpha_s3 + alpha_age + beta_s3_cum + xi + gamma

latent_rate <- array(
  data = NA,
  dim = c(19, 6791, 18, 250, 4),
  dimnames = list(
    c(c(0, 1), seq(5, 85, 5)),
    1:6791,
    2002:2019,
    1:250,
    1:4
  )
)

for (a in 1:19) {
  for (s in 1:6791) {
    latent_rate[a, s, 1, ,] = alpha_s3[s,,] + alpha_age[a,,] + xi[s, a,,]
    for (t in 2:18) {
      latent_rate[a, s, t, ,] = alpha_s3[s,,] + alpha_age[a,,] + beta_s3[s,,]*(t-1) + xi[s, a,,] + gamma[t-1,a,,]
    }
  }
}

saveRDS(
  apply(X = latent_rate, MARGIN = c(1,2,3), FUN = median),
  "G:/Small Area Methodology 2/numpyro/MSOA_female_nested_as_at_rate_median.rds"
)

saveRDS(
  apply(X = plogis(latent_rate), MARGIN = c(1,2,3), FUN = (function(x) quantile(x, p = 0.975) - quantile(x, p = 0.025))),
  "G:/Small Area Methodology 2/numpyro/MSOA_female_nested_as_at_rate_CI.rds"
)

generate_stratified_samples <- function(
    strat_df,
    posterior) {
  linear_predictor <-
    as.matrix(rep(1, nrow(strat_df))) %*% posterior$`(Intercept)` +
    as.matrix(strat_df$sex_idx) %*% posterior$sex_idx +
    as.matrix(strat_df$p_cell) %*% posterior$p_cell +
    posterior$hh_size_bucket[to_int(strat_df$hh_size_bucket), ] +
    posterior$area_idx[strat_df$area_idx, ] +
    posterior$hhh_edu[to_int(strat_df$hhh_edu), ] +
    posterior$h_water_source_2way[to_int(strat_df$h_water_source_2way), ] +
    posterior$h_toilet_type_2way[to_int(strat_df$h_toilet_type_2way), ] +
    posterior$week_idx[strat_df$week_idx, ]

  return(plogis(linear_predictor))
}
```