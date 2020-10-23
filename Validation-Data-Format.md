# Validation Data Format
Validation data is saved as flat arrays ("columns") in a ROOT tree. This section describes the content of each column.

## Indices:
- `meanId`: mean event index in a pair
- `randomId`: random events index in a pair
- `eventId`: global event number = random id + 1000 * mean id

## Input quantities:
All quantities are currently saved as flat columns but some of them describe results in all dimensions, and some are distributions per one dimension.

### 3-dimensional functions:
- `meanSC`: mean space-charge density (fC / cm^3)
- `flucSC`: space-charge density fluctuations = mean - random (fC / cm^3)
- `deltaSC`: relative space-charge density fluctuations = sum(fluctuation) / sum(mean)
- `derRefMeanSC`: difference between mean space-charge density on the positive (mean map 9) and on the negative (mean map 18) z-side (fC / cm^3)

### 1-dimensional functions:
- `z`: z, `r`: R, `phi`: phi positions (cm)
- `meanDist{z,r,phi}`: mean space-charge density z / R / RPhi distribution (fC / cm)
- `flucDist{z,r,phi}`: space-charge density fluctuations in z / R / RPhi direction = mean - random (fC / cm)
- `derRefMeanSC{z,r,phi}`: difference between mean space-charge density on the positive (mean map 9) and on the negative (mean map 18) z-side, with respect to z / R / RPhi (fC / cm)

## Predicted quantities:
- `flucDist{z,r,phi}Pred`: predicted space-charge distortion fluctuations in z / R / RPhi direction 

These are produced only if `validate_model` option is set to `True` in `database_parameters_DNN_fluctuations.yml`.

This data depends on what z-side and which output dimensions from z, R, RPhi were set by the user for predictions in the YAML configuration file.

## Not added yet:
- `deltaSC{z,r,phi}`: relative space-charge density fluctuations in z / R / RPhi direction = sum(fluctuation) / sum(mean)
