US counties are regularly updated.
Counties that existed at the beginning of the dataset may no longer exist.

To find the counties, compare the list of FIPS codes to the list in the most recent year of the data.

```R
old_fips <- c()
fips_final <- fips_list |> pluck("2021")
for (y in years) {
  print(y)
  codes <- fips_list |> pluck(str_c(y))
  difference <- setdiff(codes, fips_final)
  old_fips <- c(old_fips, difference)
}
# all the fips that aren't in 2021 (final year)
old_fips <- sort(unique(old_fips))

> old_fips
 [1] "02010" "02140" "02201" "02231" "02232" "02280" "05000" "12025" "13999"
[10] "15005" "30113" "38000" "48269" "51515" "51560" "51780" "53000"
```

Then manually fix map these counties to a new county.

```R
# Perform the mapping of old boundaries to the most recent county boundaries
# Alaska: https://www.cdc.gov/nchs/data/nvss/bridged_race/County-Geography-Changes-1990-present.pdf
# Alaska: https://www.cdc.gov/nchs/data/mortab/1999-2010CMFDocumentation.pdf
# https://www.ddorn.net/data/FIPS_County_Code_Changes.pdf
data <- data |>
  mutate(
    fips = case_when(
      fips == "02010" ~ "02013", # Aleutian Islands Census Area was replaced by two new areas, Aleutians East Borough (02013) and Aleutians West Census Area (02016)
      fips == "02140" ~ "02188", # Kobuck became Nortwest Arctic Borough
      fips == "02201" ~ "02198", # Prince of Wales-Outer Ketchikan Census Area merged into Prince of Wales-Hyder Census Area
      fips == "02231" ~ "02282", # Skagway-Yakutat-Angoon Census Area merged into Yakutat Borough (02282) and Skagway-Hoonah-Angoon Census Areas (02232)
      fips == "02232" ~ "02195", # Skagway-Hoonah-Angoon Census Area merged into Petersburg Borough (from mostly unpopulated part of Hoonah-Angoon Census Area)
      fips == "02280" ~ "02195", # Wrangell-Petersburg Census Area merged into Petersburg Borough
      # fips == "05000" ~ "", # State code for Arkansas, no county
      fips == "12025" ~ "12086", # Dade county renamed as Miami-Dade county
      # fips == "13999" ~ "", # Georgia resident of unknown county
      fips == "15005" ~ "15009", # Kalawao county merged into Maui county
      fips == "30113" ~ "30031", # Yellowstone National Park territory merged into Gallatin (FIPS 30031) and Park (FIPS 30067) counties
      # fips == "38000" ~ "", # State code for North Dakota, no county
      # fips == "48269" ~ "", # King county is the third least populous county in the US, with 265 residents in 2020. Maybe no deaths in 2021
      fips == "51515" ~ "51019", # Bedford merge into Bedford county
      fips == "51560" ~ "51005", # Clifton Forge merge into Alleghany county
      fips == "51780" ~ "51083", # South Boston merge into Halifax county
      # fips == "53000" ~ "", # State code for Washington, no county
      TRUE ~ fips
    )
  )
```