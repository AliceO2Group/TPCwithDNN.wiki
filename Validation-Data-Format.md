# Validation Data Format
Validation data is saved as flat arrays ("columns") in a ROOT tree. This section describes the content of each column.

## Indices:
- mean event index in a pair
- random events index in a pair
- global event number = random id + 10000 * mean id

## Input quantities:
All quantities are currently saved as flat columns but some of them describe results in all dimensions, and some are distributions per one dimension.

### 3-dimensional functions:
- mean space-charge density (fC / cm^3)
- random space-charge density (fC / cm^3)
- space-charge density fluctuations = mean - random (fC / cm^3)
- relative space-charge density fluctuations = sum(fluctuation) / sum(mean)
- difference between mean space-charge density on the positive (mean map 9) and on the negative (mean map 18) z-side (fC / cm^3)

### 1-dimensional functions:
- z, R, phi positions (cm)
- mean space-charge density z / R / RPhi distribution (fC / cm)
- random space-charge density z / R/ RPhi distribution (fC / cm)
- space-charge density fluctuations in z / R / RPhi direction = mean - random (fC / cm)
- difference between mean space-charge density on the positive (mean map 9) and on the negative (mean map 18) z-side, with respect to z / R / RPhi (fC / cm)

## Predicted quantities:
- predicted space-charge distortion fluctuations in z / R / RPhi direction 

These are produced only if `validate_model` option is set to `True` in `database_parameters_DNN_fluctuations.yml`.

This data depends on what z-side and which output dimensions from z, R, RPhi were set by the user for predictions in the YAML configuration file.

## Not added yet:
- relative space-charge density fluctuations in z / R / RPhi direction = sum(fluctuation) / sum(mean)
