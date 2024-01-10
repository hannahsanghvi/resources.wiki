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
## numpyro model
### Age effect

### Spatial effects

### Temporal effects

### Interactions

### Covariates

## An example: age-time interaction