# Madrid Traffic Accidents

Shared conventions for all analysis projects are in `../CLAUDE.md` (loaded automatically).

## Dataset

- Source: datos.madrid.es, dataset 300228 "Accidentes de tráfico de la Ciudad de Madrid" (Policía Municipal).
  Downloaded manually (no Kaggle, no download script); originals also in `~/Downloads`.
- Field definitions: `data/raw/300228-29-accidentes-trafico-detalle.pdf` (Spanish, Nov 2023 version)
- Profile: `reports/data-profile.md`, regenerated with `.venv/bin/python scripts/profile_data.py`
- Workflow differs from the default: Python is used only for `01-initial-analysis` and
  `02-data-preparation` (clean + combine years). Charts are built in Tableau from `data/processed/`;
  there is no `03-exploratory-data-analysis` notebook.

## Data notes

- 7 CSVs, one per year; file number ≠ year: `-11`=2019, `-8`=2020, `-33`=2021, `-5`=2022, `-3`=2023, `-2`=2024, `-1`=2025.
- All files: UTF-8 with BOM, `;` separator, CRLF, same 19 columns in the same order. ~322k rows total.
- **Grain: one row per person involved** (drivers, passengers, pedestrians, witnesses), not per accident.
  `num_expediente` identifies the accident; its year prefix can be the previous year (e.g. `2018S…` in the 2019 file).
- Missing values are the literal string `NULL` in 2019–2023 and empty in 2024–2025 (pandas reads both as NaN).
- `fecha` is `dd/mm/yyyy`; `hora` is `H:MM:SS` without a leading zero. The PDF says hour is recorded in 1-hour ranges, but values have minutes.
- `lesividad`/`cod_lesividad`: ~42–47% blank. Per the PDF, **blank = "Sin asistencia sanitaria"** (same meaning as code 14).
  Code 77 = "Se desconoce". Codes 1, 2, 5, 6, 7 = leve, 3 = grave, 4 = fallecido (within 24 h).
- `positiva_droga`: per the PDF, values are only `NULL` or `1` (~99.7% NULL).
- `positiva_alcohol`: `N`/`S`, ~0.2–0.5% missing.
- `estado_meteorológico` (column name has an accent): ~10–12% missing plus a separate `Se desconoce` value; `LLuvia intensa` has a double capital L.
- 2020 file: `coordenada_x_utm`/`coordenada_y_utm` contain 6 Excel error values `#¡VALOR!`, so the columns load as text.
- Coordinates are UTM metres; the zone/datum isn't stated in the PDF (Madrid is UTM zone 30N). A handful of rows per year have none.
- ~4% fully duplicated rows in every file. With person-level grain these may be different people with identical attributes.
- Category sets vary by year: `tipo_vehiculo` 30–37 distinct values; `tipo_persona` gains `Peatón (atropello sc)` in 2025; `tipo_accidente` 12–13 values.
- `localizacion`: some case-only variants (`km`/`KM`) and trailing whitespace.
