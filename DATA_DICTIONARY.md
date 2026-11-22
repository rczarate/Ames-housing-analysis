# Data dictionary and provenance

The source is `AmesHousing::ames_raw`, **2,930 rows × 82 original fields**. All original fields remain available in the `housing` object in notebook 01. Field names are converted to syntactically valid R names with `make.names()` (for example `Gr Liv Area` becomes `Gr.Liv.Area`; `1st Flr SF` becomes `X1st.Flr.SF`). See `?AmesHousing::ames_raw` for the complete original 82-field dictionary and categorical definitions.

## Key variables used in the analysis

| Field | Meaning |
|---|---|
| `SalePrice` | Recorded property sale price (USD) |
| `Lot.Area` | Lot size in square feet |
| `Lot.Frontage` | Street frontage (feet) |
| `Gr.Liv.Area` | Above-grade living area (square feet) |
| `Bedroom.AbvGr` | Bedrooms above grade |
| `Pool.Area` | Pool area (square feet) |
| `has_pool` | **Derived**: 1 if `Pool.Area > 0`, otherwise 0 |
| `Overall.Qual` | Overall material and finish quality |
| `Total.Bsmt.SF` | Total basement area |
| `BsmtFin.SF.1` | Type 1 finished basement area |
| `Garage.Area` | Garage area |
| `Neighborhood` | Neighborhood category |
| `Garage.Finish` | Garage interior finish category |
| `Kitchen.Qual` | Kitchen quality category |
| `Year.Built` | Original construction year |
| `Year.Remod.Add` | Remodel or addition year |
| `Mas.Vnr.Area` | Masonry veneer area |
| `Full.Bath` | Full bathrooms above grade |
| `Fireplaces` | Number of fireplaces |

`data/model_data.rds` and `data/models.rds` are **generated locally**, not provided data. Original `Order` and `PID` are record identifiers and not modeled as numeric predictors.


**Revision:** `model_data.rds` retains all 82 raw Ames fields plus the `has_pool` indicator for traceability; only a prespecified subset enters fitted regression formulas.
