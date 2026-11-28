# Data Profile

_Generated 2026-11-28 15:37 by `scripts/profile_data.py`. Re-run the script to regenerate this file, and don't edit it by hand._

This file lists facts about the raw data and flags things to check. It doesn't interpret them; the decisions belong in the data-preparation notebook.

| File                                                                                         | Rows   | Columns | Size    | Encoding | Flags |
| -------------------------------------------------------------------------------------------- | ------ | ------- | ------- | -------- | ----- |
| [300228-1-accidentes-trafico-detalle-csv.csv](#300228-1-accidentes-trafico-detalle-csvcsv)   | 51,067 | 19      | 9.8 MB  | `utf-8`  | 10    |
| [300228-11-accidentes-trafico-detalle-csv.csv](#300228-11-accidentes-trafico-detalle-csvcsv) | 51,811 | 19      | 10.5 MB | `utf-8`  | 11    |
| [300228-2-accidentes-trafico-detalle-csv.csv](#300228-2-accidentes-trafico-detalle-csvcsv)   | 49,340 | 19      | 9.5 MB  | `utf-8`  | 9     |
| [300228-3-accidentes-trafico-detalle-csv.csv](#300228-3-accidentes-trafico-detalle-csvcsv)   | 48,830 | 19      | 9.8 MB  | `utf-8`  | 10    |
| [300228-33-accidentes-trafico-detalle-csv.csv](#300228-33-accidentes-trafico-detalle-csvcsv) | 41,783 | 19      | 8.4 MB  | `utf-8`  | 9     |
| [300228-5-accidentes-trafico-detalle-csv.csv](#300228-5-accidentes-trafico-detalle-csvcsv)   | 47,053 | 19      | 9.5 MB  | `utf-8`  | 10    |
| [300228-8-accidentes-trafico-detalle-csv.csv](#300228-8-accidentes-trafico-detalle-csvcsv)   | 32,433 | 19      | 6.6 MB  | `utf-8`  | 11    |

## 300228-1-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 51,067 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 48 MB
- **Fully duplicated rows:** 2,065 (4.0%)
- **Columns with missing values:** 9 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**1:1 mappings** (each value of one column matches exactly one value of the other, e.g. an ID and its name):

- `cod_distrito` ↔ `distrito`

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.7% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `%d/%m/%Y`)
- `hora`: dates stored as text (format `mixed formats`)

**Inconsistent spelling/case:**

- `localizacion`: 2 values differ only by letter case, e.g. 'AVDA. ARCENTALES / …' / 'AVDA. ARCENTALES / …'; 'AVDA. PABLO NERUDA …' / 'AVDA. PABLO NERUDA …'

**Whole numbers stored as float:**

- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `coordenada_x_utm`: whole numbers stored as float (because of missing values)
- `coordenada_y_utm`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 21,688 | 2025S056106, 2025S042117, 2025S109037                                        |
| 2   | `fecha`                | date (text) (str) | –              | 365    | 28/11/2025, 23/10/2025, 16/12/2025                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,289  | 14:30:00, 18:30:00, 18:00:00                                                 |
| 4   | `localizacion`         | text (str)        | 3 (<0.1%)      | 15,587 | AUTOV. M-23, 0, AUTOV. A-42, +00500S, AUTOV. A-2, +00500E                    |
| 5   | `numero`               | text (str)        | –              | 1,808  | 1, 2, 0                                                                      |
| 6   | `cod_distrito`         | numeric (int64)   | –              | 21     | 11, 13, 4                                                                    |
| 7   | `distrito`             | text (str)        | –              | 21     | CARABANCHEL, PUENTE DE VALLECAS, SALAMANCA                                   |
| 8   | `tipo_accidente`       | text (str)        | –              | 13     | Colisión fronto-lateral, Alcance, Colisión lateral                           |
| 9   | `estado_meteorológico` | text (str)        | 6,050 (11.8%)  | 7      | Despejado, Nublado, Lluvia débil                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 429 (0.8%)     | 32     | Turismo, Furgoneta, Motocicleta hasta 125cc                                  |
| 11  | `tipo_persona`         | text (str)        | –              | 4      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | Desconocido, De 45 a 49 años, De 30 a 34 años                                |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 22,625 (44.3%) | 8      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 22,625 (44.3%) | 8      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | numeric (float64) | 15 (<0.1%)     | 10,561 | 441507, 442086, 441305                                                       |
| 17  | `coordenada_y_utm`     | numeric (float64) | 15 (<0.1%)     | 11,398 | 4.47075e+06, 4.47571e+06, 4.47072e+06                                        |
| 18  | `positiva_alcohol`     | text (str)        | 204 (0.4%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 50,933 (99.7%) | 1      | 1                                                                            |

### Numeric columns

| Column             | Min       | 25%       | Median    | Mean         | 75%       | Max       | Std      | Zeros | Negative | IQR outliers |
| ------------------ | --------- | --------- | --------- | ------------ | --------- | --------- | -------- | ----- | -------- | ------------ |
| `cod_distrito`     | 1         | 5         | 10        | 9.92         | 14        | 21        | 5.62     | 0%    | 0%       | 0%           |
| `cod_lesividad`    | 1         | 7         | 14        | 10.42        | 14        | 14        | 4.66     | 0%    | 0%       | 0%           |
| `coordenada_x_utm` | 429,064   | 439,866   | 441,806   | 442,090.80   | 444,033   | 454,612   | 3,553.92 | 0%    | 0%       | 2.7%         |
| `coordenada_y_utm` | 4,463,092 | 4,471,681 | 4,474,668 | 4,474,697.12 | 4,477,506 | 4,498,181 | 4,001.59 | 0%    | 0%       | <0.1%        |
| `positiva_droga`   | 1         | 1         | 1         | 1            | 1         | 1         | 0        | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `%d/%m/%Y`      | 2025-01-01       | 2025-12-31       | 364         | 365           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:59 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 11 7.4% · 13 7.3% · 4 7.0% · 5 6.9% · 15 6.5% · 8 5.5% · … +15 more
- **`distrito`** (21): CARABANCHEL 7.4% · PUENTE DE VALLECAS 7.3% · SALAMANCA 7.0% · CHAMARTÍN 6.9% · CIUDAD LINEAL 6.5% · FUENCARRAL-EL PARDO 5.5% · … +15 more
- **`tipo_accidente`** (13): Colisión fronto-lateral 25.7% · Alcance 24.8% · Colisión lateral 16.0% · Choque contra obstáculo fijo 10.6% · Atropello a persona 6.2% · Caída 5.3% · … +7 more
- **`estado_meteorológico`** (7): Despejado 70.1% · Nublado 7.9% · Lluvia débil 7.8% · LLuvia intensa 1.7% · Se desconoce 0.7% · Granizando <0.1% · … +1 more · _missing_ 11.8%
- **`tipo_persona`** (4): Conductor 80.3% · Pasajero 16.4% · Peatón 3.3% · Peatón (atropello sc) <0.1%
- **`rango_edad`** (18): Desconocido 10.6% · De 45 a 49 años 10.0% · De 30 a 34 años 9.9% · De 25 a 29 años 9.6% · De 40 a 44 años 9.1% · De 50 a 54 años 9.1% · … +12 more
- **`sexo`** (3): Hombre 60.3% · Mujer 29.3% · Desconocido 10.4%
- **`cod_lesividad`** (8): 14 33.5% · 7 11.4% · 2 3.6% · 1 3.0% · 6 2.2% · 5 1.1% · … +2 more · _missing_ 44.3%
- **`lesividad`** (8): Sin asistencia sanitaria 33.5% · Asistencia sanitaria sólo en … 11.4% · Ingreso inferior o igual a 24… 3.6% · Atención en urgencias sin pos… 3.0% · Asistencia sanitaria inmediat… 2.2% · Asistencia sanitaria ambulato… 1.1% · … +2 more · _missing_ 44.3%
- **`positiva_alcohol`** (2): N 97.0% · S 2.6% · _missing_ 0.4%

## 300228-11-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 51,811 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 49 MB
- **Fully duplicated rows:** 2,076 (4.0%)
- **Columns with missing values:** 8 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**1:1 mappings** (each value of one column matches exactly one value of the other, e.g. an ID and its name):

- `cod_distrito` ↔ `distrito`

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.7% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `%d/%m/%Y`)
- `hora`: dates stored as text (format `mixed formats`)

**Leading/trailing whitespace:**

- `localizacion`: 84 values have leading/trailing whitespace

**Inconsistent spelling/case:**

- `localizacion`: 7 values differ only by letter case, e.g. 'AUTOV. M-23, km 1' / 'AUTOV. M-23, KM 1'; 'AUTOV. M-30 CALZADA…' / 'AUTOV. M-30 calzada…'; 'AUTOV. M-30, +00500…' / 'AUTOV. M-30, +00500…'

**Whole numbers stored as float:**

- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `coordenada_x_utm`: whole numbers stored as float (because of missing values)
- `coordenada_y_utm`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 21,934 | 2019S036555, 2019S000625, 2019S013324                                        |
| 2   | `fecha`                | date (text) (str) | –              | 365    | 05/04/2019, 31/05/2019, 24/04/2019                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,214  | 18:00:00, 19:30:00, 20:00:00                                                 |
| 4   | `localizacion`         | text (str)        | –              | 15,853 | AUTOV. M-30, +01100I, AUTOV. A-42, +00500E, AUTOV. A-42, +00500S             |
| 5   | `numero`               | text (str)        | –              | 823    | 1, 2, 0                                                                      |
| 6   | `cod_distrito`         | numeric (int64)   | –              | 21     | 4, 13, 5                                                                     |
| 7   | `distrito`             | text (str)        | –              | 21     | SALAMANCA, PUENTE DE VALLECAS, CHAMARTÍN                                     |
| 8   | `tipo_accidente`       | text (str)        | –              | 13     | Colisión fronto-lateral, Alcance, Colisión lateral                           |
| 9   | `estado_meteorológico` | text (str)        | 5,130 (9.9%)   | 7      | Despejado, Lluvia débil, Nublado                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 176 (0.3%)     | 30     | Turismo, Motocicleta > 125cc, Furgoneta                                      |
| 11  | `tipo_persona`         | text (str)        | –              | 3      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | De 40 a 44 años, De 25 a 29 años, De 35 a 39 años                            |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 21,769 (42.0%) | 9      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 21,769 (42.0%) | 9      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | numeric (float64) | 2 (<0.1%)      | 10,374 | 443978, 443227, 444293                                                       |
| 17  | `coordenada_y_utm`     | numeric (float64) | 2 (<0.1%)      | 11,170 | 4.47247e+06, 4.47313e+06, 4.47659e+06                                        |
| 18  | `positiva_alcohol`     | text (str)        | 109 (0.2%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 51,649 (99.7%) | 1      | 1                                                                            |

### Numeric columns

| Column             | Min       | 25%       | Median    | Mean         | 75%       | Max       | Std      | Zeros | Negative | IQR outliers |
| ------------------ | --------- | --------- | --------- | ------------ | --------- | --------- | -------- | ----- | -------- | ------------ |
| `cod_distrito`     | 1         | 5         | 10        | 9.80         | 14        | 21        | 5.67     | 0%    | 0%       | 0%           |
| `cod_lesividad`    | 1         | 7         | 14        | 10.08        | 14        | 77        | 4.67     | 0%    | 0%       | <0.1%        |
| `coordenada_x_utm` | 429,096   | 439,986   | 441,828   | 442,161.51   | 444,060   | 454,883   | 3,474.89 | 0%    | 0%       | 2.8%         |
| `coordenada_y_utm` | 4,464,254 | 4,471,870 | 4,475,076 | 4,474,908.28 | 4,477,577 | 4,489,013 | 3,854.06 | 0%    | 0%       | <0.1%        |
| `positiva_droga`   | 1         | 1         | 1         | 1            | 1         | 1         | 0        | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `%d/%m/%Y`      | 2019-01-01       | 2019-12-31       | 364         | 365           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:58 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 4 7.9% · 13 7.8% · 5 7.5% · 11 6.6% · 15 6.5% · 20 5.4% · … +15 more
- **`distrito`** (21): SALAMANCA 7.9% · PUENTE DE VALLECAS 7.8% · CHAMARTÍN 7.5% · CARABANCHEL 6.6% · CIUDAD LINEAL 6.5% · SAN BLAS-CANILLEJAS 5.4% · … +15 more
- **`tipo_accidente`** (13): Colisión fronto-lateral 24.9% · Alcance 23.6% · Colisión lateral 14.5% · Choque contra obstáculo fijo 11.4% · Colisión múltiple 7.3% · Atropello a persona 6.9% · … +7 more
- **`estado_meteorológico`** (7): Despejado 77.2% · Lluvia débil 6.7% · Nublado 3.6% · Se desconoce 1.3% · LLuvia intensa 1.3% · Granizando <0.1% · … +1 more · _missing_ 9.9%
- **`tipo_persona`** (3): Conductor 80.3% · Pasajero 16.2% · Peatón 3.5%
- **`rango_edad`** (18): De 40 a 44 años 11.1% · De 25 a 29 años 10.8% · De 35 a 39 años 10.8% · De 30 a 34 años 10.6% · Desconocido 10.2% · De 45 a 49 años 9.6% · … +12 more
- **`sexo`** (3): Hombre 60.7% · Mujer 29.5% · Desconocido 9.7%
- **`cod_lesividad`** (9): 14 32.1% · 7 13.7% · 2 4.2% · 6 3.0% · 1 2.6% · 5 1.4% · … +3 more · _missing_ 42.0%
- **`lesividad`** (9): Sin asistencia sanitaria 32.1% · Asistencia sanitaria sólo en … 13.7% · Ingreso inferior o igual a 24… 4.2% · Asistencia sanitaria inmediat… 3.0% · Atención en urgencias sin pos… 2.6% · Asistencia sanitaria ambulato… 1.4% · … +3 more · _missing_ 42.0%
- **`positiva_alcohol`** (2): N 97.3% · S 2.5% · _missing_ 0.2%

## 300228-2-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 49,340 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 47 MB
- **Fully duplicated rows:** 2,053 (4.2%)
- **Columns with missing values:** 9 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**1:1 mappings** (each value of one column matches exactly one value of the other, e.g. an ID and its name):

- `cod_distrito` ↔ `distrito`

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.6% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `%d/%m/%Y`)
- `hora`: dates stored as text (format `mixed formats`)

**Whole numbers stored as float:**

- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `coordenada_x_utm`: whole numbers stored as float (because of missing values)
- `coordenada_y_utm`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 20,698 | 2024S026225, 2024S017570, 2024S033833                                        |
| 2   | `fecha`                | date (text) (str) | –              | 366    | 08/03/2024, 12/12/2024, 13/12/2024                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,256  | 19:00:00, 14:00:00, 18:00:00                                                 |
| 4   | `localizacion`         | text (str)        | –              | 15,131 | AUTOV. A-2, +00500E, AUTOV. A-42, +00500E, AVDA. ANDALUCIA / AUTOV…          |
| 5   | `numero`               | text (str)        | –              | 1,759  | 1, 2, 0                                                                      |
| 6   | `cod_distrito`         | numeric (int64)   | –              | 21     | 13, 5, 11                                                                    |
| 7   | `distrito`             | text (str)        | –              | 21     | PUENTE DE VALLECAS, CHAMARTÍN, CARABANCHEL                                   |
| 8   | `tipo_accidente`       | text (str)        | 5 (<0.1%)      | 12     | Colisión fronto-lateral, Alcance, Colisión lateral                           |
| 9   | `estado_meteorológico` | text (str)        | 5,916 (12.0%)  | 7      | Despejado, Nublado, Lluvia débil                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 394 (0.8%)     | 32     | Turismo, Motocicleta hasta 125cc, Furgoneta                                  |
| 11  | `tipo_persona`         | text (str)        | –              | 3      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | Desconocido, De 45 a 49 años, De 30 a 34 años                                |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 21,996 (44.6%) | 9      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 21,996 (44.6%) | 9      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | numeric (float64) | 6 (<0.1%)      | 10,131 | 441507, 442306, 443927                                                       |
| 17  | `coordenada_y_utm`     | numeric (float64) | 6 (<0.1%)      | 10,997 | 4.47659e+06, 4.47654e+06, 4.47168e+06                                        |
| 18  | `positiva_alcohol`     | text (str)        | 167 (0.3%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 49,137 (99.6%) | 1      | 1                                                                            |

### Numeric columns

| Column             | Min       | 25%       | Median    | Mean         | 75%       | Max       | Std      | Zeros | Negative | IQR outliers |
| ------------------ | --------- | --------- | --------- | ------------ | --------- | --------- | -------- | ----- | -------- | ------------ |
| `cod_distrito`     | 1         | 5         | 10        | 9.77         | 14        | 21        | 5.64     | 0%    | 0%       | 0%           |
| `cod_lesividad`    | 1         | 7         | 14        | 10.33        | 14        | 77        | 4.70     | 0%    | 0%       | <0.1%        |
| `coordenada_x_utm` | 429,177   | 439,893   | 441,749   | 442,073.61   | 443,998   | 454,754   | 3,475.95 | 0%    | 0%       | 2.7%         |
| `coordenada_y_utm` | 4,463,657 | 4,471,611 | 4,474,652 | 4,474,660.99 | 4,477,470 | 4,492,208 | 3,962.81 | 0%    | 0%       | <0.1%        |
| `positiva_droga`   | 1         | 1         | 1         | 1            | 1         | 1         | 0        | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `%d/%m/%Y`      | 2024-01-01       | 2024-12-31       | 365         | 366           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:59 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 13 8.1% · 5 7.2% · 11 7.2% · 4 6.6% · 15 6.2% · 1 5.7% · … +15 more
- **`distrito`** (21): PUENTE DE VALLECAS 8.1% · CHAMARTÍN 7.2% · CARABANCHEL 7.2% · SALAMANCA 6.6% · CIUDAD LINEAL 6.2% · CENTRO 5.7% · … +15 more
- **`tipo_accidente`** (12): Colisión fronto-lateral 26.8% · Alcance 24.5% · Colisión lateral 16.2% · Choque contra obstáculo fijo 10.8% · Atropello a persona 6.2% · Caída 5.4% · … +6 more · _missing_ <0.1%
- **`estado_meteorológico`** (7): Despejado 74.5% · Nublado 7.0% · Lluvia débil 4.9% · LLuvia intensa 0.9% · Se desconoce 0.7% · Granizando <0.1% · … +1 more · _missing_ 12.0%
- **`tipo_persona`** (3): Conductor 80.2% · Pasajero 16.5% · Peatón 3.3%
- **`rango_edad`** (18): Desconocido 10.8% · De 45 a 49 años 10.1% · De 30 a 34 años 9.8% · De 25 a 29 años 9.8% · De 40 a 44 años 9.5% · De 35 a 39 años 9.3% · … +12 more
- **`sexo`** (3): Hombre 60.4% · Mujer 29.0% · Desconocido 10.6%
- **`cod_lesividad`** (9): 14 32.7% · 7 11.7% · 2 3.8% · 1 2.7% · 6 2.3% · 3 1.2% · … +3 more · _missing_ 44.6%
- **`lesividad`** (9): Sin asistencia sanitaria 32.7% · Asistencia sanitaria sólo en … 11.7% · Ingreso inferior o igual a 24… 3.8% · Atención en urgencias sin pos… 2.7% · Asistencia sanitaria inmediat… 2.3% · Ingreso superior a 24 horas 1.2% · … +3 more · _missing_ 44.6%
- **`positiva_alcohol`** (2): N 96.8% · S 2.9% · _missing_ 0.3%

## 300228-3-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 48,830 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 46 MB
- **Fully duplicated rows:** 2,029 (4.2%)
- **Columns with missing values:** 11 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.6% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `%d/%m/%Y`)
- `hora`: dates stored as text (format `mixed formats`)

**Inconsistent spelling/case:**

- `localizacion`: 3 values differ only by letter case, e.g. 'AVDA. ALBUFERA / RA…' / 'AVDA. ALBUFERA / ra…'; 'AVDA. LUIS ARAGONES…' / 'AVDA. LUIS ARAGONES…'; 'PLAZA. CANOVAS DEL …' / 'PLAZA. CANOVAS DEL …'

**Whole numbers stored as float:**

- `cod_distrito`: whole numbers stored as float (because of missing values)
- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `coordenada_x_utm`: whole numbers stored as float (because of missing values)
- `coordenada_y_utm`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 20,672 | 2023S039284, 2023S019009, 2023S034849                                        |
| 2   | `fecha`                | date (text) (str) | –              | 365    | 20/12/2023, 15/12/2023, 09/06/2023                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,250  | 19:00:00, 18:00:00, 18:30:00                                                 |
| 4   | `localizacion`         | text (str)        | –              | 15,924 | AUTOV. A-2, +00500E, AUTOV. A-42, +00500E, PASEO. CASTELLANA / PLA…          |
| 5   | `numero`               | text (str)        | 3 (<0.1%)      | 1,717  | 1, 2, 3                                                                      |
| 6   | `cod_distrito`         | numeric (float64) | 3 (<0.1%)      | 21     | 13, 5, 11                                                                    |
| 7   | `distrito`             | text (str)        | 3 (<0.1%)      | 21     | PUENTE DE VALLECAS, CHAMARTÍN, CARABANCHEL                                   |
| 8   | `tipo_accidente`       | text (str)        | –              | 13     | Colisión fronto-lateral, Alcance, Colisión lateral                           |
| 9   | `estado_meteorológico` | text (str)        | 5,703 (11.7%)  | 6      | Despejado, Nublado, Lluvia débil                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 378 (0.8%)     | 34     | Turismo, Motocicleta hasta 125cc, Furgoneta                                  |
| 11  | `tipo_persona`         | text (str)        | –              | 3      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | Desconocido, De 30 a 34 años, De 45 a 49 años                                |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 22,885 (46.9%) | 9      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 22,885 (46.9%) | 9      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | numeric (float64) | 9 (<0.1%)      | 10,170 | 442311, 438876, 441507                                                       |
| 17  | `coordenada_y_utm`     | numeric (float64) | 9 (<0.1%)      | 11,071 | 4.47122e+06, 4.4762e+06, 4.4767e+06                                          |
| 18  | `positiva_alcohol`     | text (str)        | 182 (0.4%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 48,615 (99.6%) | 1      | 1                                                                            |

### Numeric columns

| Column             | Min       | 25%       | Median    | Mean         | 75%       | Max       | Std      | Zeros | Negative | IQR outliers |
| ------------------ | --------- | --------- | --------- | ------------ | --------- | --------- | -------- | ----- | -------- | ------------ |
| `cod_distrito`     | 1         | 5         | 10        | 9.94         | 15        | 21        | 5.70     | 0%    | 0%       | 0%           |
| `cod_lesividad`    | 1         | 7         | 14        | 10.04        | 14        | 77        | 4.81     | 0%    | 0%       | <0.1%        |
| `coordenada_x_utm` | 429,081   | 439,957   | 441,777   | 442,165.39   | 444,085   | 455,483   | 3,519.49 | 0%    | 0%       | 2.7%         |
| `coordenada_y_utm` | 4,463,487 | 4,471,611 | 4,474,699 | 4,474,680.44 | 4,477,475 | 4,495,568 | 4,003.97 | 0%    | 0%       | <0.1%        |
| `positiva_droga`   | 1         | 1         | 1         | 1            | 1         | 1         | 0        | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `%d/%m/%Y`      | 2023-01-01       | 2023-12-31       | 364         | 365           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:59 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 13 7.9% · 5 6.9% · 11 6.7% · 4 6.5% · 15 6.4% · 1 6.0% · … +15 more · _missing_ <0.1%
- **`distrito`** (21): PUENTE DE VALLECAS 7.9% · CHAMARTÍN 6.9% · CARABANCHEL 6.7% · SALAMANCA 6.5% · CIUDAD LINEAL 6.4% · CENTRO 6.0% · … +15 more · _missing_ <0.1%
- **`tipo_accidente`** (13): Colisión fronto-lateral 25.3% · Alcance 24.2% · Colisión lateral 15.4% · Choque contra obstáculo fijo 11.3% · Atropello a persona 6.7% · Colisión múltiple 6.2% · … +7 more
- **`estado_meteorológico`** (6): Despejado 75.8% · Nublado 6.7% · Lluvia débil 4.1% · LLuvia intensa 1.1% · Se desconoce 0.6% · Granizando <0.1% · _missing_ 11.7%
- **`tipo_persona`** (3): Conductor 80.2% · Pasajero 16.2% · Peatón 3.7%
- **`rango_edad`** (18): Desconocido 10.9% · De 30 a 34 años 10.0% · De 45 a 49 años 9.9% · De 40 a 44 años 9.9% · De 25 a 29 años 9.5% · De 35 a 39 años 9.3% · … +12 more
- **`sexo`** (3): Hombre 60.4% · Mujer 28.9% · Desconocido 10.7%
- **`cod_lesividad`** (9): 14 29.6% · 7 12.1% · 2 3.9% · 1 2.9% · 6 2.2% · 5 1.2% · … +3 more · _missing_ 46.9%
- **`lesividad`** (9): Sin asistencia sanitaria 29.6% · Asistencia sanitaria sólo en … 12.1% · Ingreso inferior o igual a 24… 3.9% · Atención en urgencias sin pos… 2.9% · Asistencia sanitaria inmediat… 2.2% · Asistencia sanitaria ambulato… 1.2% · … +3 more · _missing_ 46.9%
- **`positiva_alcohol`** (2): N 96.7% · S 2.9% · _missing_ 0.4%

## 300228-33-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 41,783 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 40 MB
- **Fully duplicated rows:** 1,817 (4.3%)
- **Columns with missing values:** 13 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.8% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `%d/%m/%Y`)
- `hora`: dates stored as text (format `mixed formats`)

**Whole numbers stored as float:**

- `cod_distrito`: whole numbers stored as float (because of missing values)
- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `coordenada_x_utm`: whole numbers stored as float (because of missing values)
- `coordenada_y_utm`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 17,952 | 2021S024511, 2021S024955, 2021S023153                                        |
| 2   | `fecha`                | date (text) (str) | –              | 365    | 03/12/2021, 22/10/2021, 05/11/2021                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,106  | 14:30:00, 16:00:00, 18:30:00                                                 |
| 4   | `localizacion`         | text (str)        | –              | 13,500 | AUTOV. M-30, +01100I, AVDA. ANDALUCIA / AUTOV…, AUTOV. M-23, 0               |
| 5   | `numero`               | text (str)        | 3 (<0.1%)      | 768    | 1, 2, 0                                                                      |
| 6   | `cod_distrito`         | numeric (float64) | 3 (<0.1%)      | 21     | 13, 4, 15                                                                    |
| 7   | `distrito`             | text (str)        | 3 (<0.1%)      | 21     | PUENTE DE VALLECAS, SALAMANCA, CIUDAD LINEAL                                 |
| 8   | `tipo_accidente`       | text (str)        | 4 (<0.1%)      | 13     | Colisión fronto-lateral, Alcance, Colisión lateral                           |
| 9   | `estado_meteorológico` | text (str)        | 4,428 (10.6%)  | 7      | Despejado, Nublado, Lluvia débil                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 54 (0.1%)      | 37     | Turismo, Motocicleta hasta 125cc, Furgoneta                                  |
| 11  | `tipo_persona`         | text (str)        | 3 (<0.1%)      | 3      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | Desconocido, De 25 a 29 años, De 40 a 44 años                                |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 18,964 (45.4%) | 8      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 18,964 (45.4%) | 8      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | numeric (float64) | 12 (<0.1%)     | 9,430  | 441558, 443390, 441140                                                       |
| 17  | `coordenada_y_utm`     | numeric (float64) | 12 (<0.1%)     | 10,206 | 4.47247e+06, 4.47414e+06, 4.47247e+06                                        |
| 18  | `positiva_alcohol`     | text (str)        | 167 (0.4%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 41,694 (99.8%) | 1      | 1                                                                            |

### Numeric columns

| Column             | Min       | 25%          | Median    | Mean         | 75%       | Max       | Std      | Zeros | Negative | IQR outliers |
| ------------------ | --------- | ------------ | --------- | ------------ | --------- | --------- | -------- | ----- | -------- | ------------ |
| `cod_distrito`     | 1         | 5            | 10        | 9.89         | 14        | 21        | 5.61     | 0%    | 0%       | 0%           |
| `cod_lesividad`    | 1         | 7            | 14        | 10.00        | 14        | 14        | 4.74     | 0%    | 0%       | 0%           |
| `coordenada_x_utm` | 429,078   | 439,904      | 441,777   | 442,087.28   | 443,996   | 454,178   | 3,435.29 | 0%    | 0%       | 2.6%         |
| `coordenada_y_utm` | 4,463,455 | 4,471,734.50 | 4,474,815 | 4,474,754.15 | 4,477,463 | 4,495,115 | 3,933.43 | 0%    | 0%       | <0.1%        |
| `positiva_droga`   | 1         | 1            | 1         | 1            | 1         | 1         | 0        | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `%d/%m/%Y`      | 2021-01-01       | 2021-12-31       | 364         | 365           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:59 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 13 8.0% · 4 7.4% · 15 6.8% · 11 6.5% · 5 6.5% · 9 5.5% · … +15 more · _missing_ <0.1%
- **`distrito`** (21): PUENTE DE VALLECAS 8.0% · SALAMANCA 7.4% · CIUDAD LINEAL 6.8% · CARABANCHEL 6.5% · CHAMARTÍN 6.5% · MONCLOA-ARAVACA 5.5% · … +15 more · _missing_ <0.1%
- **`tipo_accidente`** (13): Colisión fronto-lateral 24.3% · Alcance 23.6% · Colisión lateral 13.7% · Choque contra obstáculo fijo 13.3% · Colisión múltiple 7.5% · Caída 6.7% · … +7 more · _missing_ <0.1%
- **`estado_meteorológico`** (7): Despejado 76.3% · Nublado 5.1% · Lluvia débil 5.0% · LLuvia intensa 1.5% · Se desconoce 1.0% · Nevando 0.5% · … +1 more · _missing_ 10.6%
- **`tipo_persona`** (3): Conductor 80.9% · Pasajero 15.9% · Peatón 3.2% · _missing_ <0.1%
- **`rango_edad`** (18): Desconocido 11.2% · De 25 a 29 años 10.7% · De 40 a 44 años 10.3% · De 30 a 34 años 10.3% · De 35 a 39 años 9.7% · De 45 a 49 años 9.6% · … +12 more
- **`sexo`** (3): Hombre 60.2% · Mujer 28.9% · Desconocido 10.9%
- **`cod_lesividad`** (8): 14 30.2% · 7 12.6% · 2 3.7% · 1 3.2% · 6 2.3% · 3 1.3% · … +2 more · _missing_ 45.4%
- **`lesividad`** (8): Sin asistencia sanitaria 30.2% · Asistencia sanitaria sólo en … 12.6% · Ingreso inferior o igual a 24… 3.7% · Atención en urgencias sin pos… 3.2% · Asistencia sanitaria inmediat… 2.3% · Ingreso superior a 24 horas 1.3% · … +2 more · _missing_ 45.4%
- **`positiva_alcohol`** (2): N 96.5% · S 3.1% · _missing_ 0.4%

## 300228-5-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 47,053 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 45 MB
- **Fully duplicated rows:** 1,988 (4.2%)
- **Columns with missing values:** 8 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**1:1 mappings** (each value of one column matches exactly one value of the other, e.g. an ID and its name):

- `cod_distrito` ↔ `distrito`

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.7% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `%d/%m/%Y`)
- `hora`: dates stored as text (format `mixed formats`)

**Inconsistent spelling/case:**

- `localizacion`: 7 values differ only by letter case, e.g. 'AUTOV. A-2 / torrel…' / 'AUTOV. A-2 / TORREL…'; 'AUTOV. M-30, pk 31,…' / 'AUTOV. M-30, PK 31,…'; 'CALL. CONDE DE PEÑA…' / 'CALL. CONDE DE PEÑA…'

**Whole numbers stored as float:**

- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `coordenada_x_utm`: whole numbers stored as float (because of missing values)
- `coordenada_y_utm`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 20,212 | 2022S002867, 2022S000670, 2022S009268                                        |
| 2   | `fecha`                | date (text) (str) | –              | 365    | 08/02/2022, 16/12/2022, 18/11/2022                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,207  | 20:00:00, 20:30:00, 15:30:00                                                 |
| 4   | `localizacion`         | text (str)        | –              | 15,146 | AUTOV. A-2, +00500E, AUTOV. M-30, +01100I, AUTOV. M-30, +00800I              |
| 5   | `numero`               | text (str)        | –              | 913    | 1, 2, 3                                                                      |
| 6   | `cod_distrito`         | numeric (int64)   | –              | 21     | 13, 4, 5                                                                     |
| 7   | `distrito`             | text (str)        | –              | 21     | PUENTE DE VALLECAS, SALAMANCA, CHAMARTÍN                                     |
| 8   | `tipo_accidente`       | text (str)        | –              | 13     | Colisión fronto-lateral, Alcance, Colisión lateral                           |
| 9   | `estado_meteorológico` | text (str)        | 5,290 (11.2%)  | 7      | Despejado, Nublado, Lluvia débil                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 199 (0.4%)     | 32     | Turismo, Motocicleta hasta 125cc, Furgoneta                                  |
| 11  | `tipo_persona`         | text (str)        | –              | 3      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | Desconocido, De 25 a 29 años, De 40 a 44 años                                |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 22,148 (47.1%) | 9      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 22,148 (47.1%) | 9      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | numeric (float64) | 10 (<0.1%)     | 10,111 | 438909, 442904, 441508                                                       |
| 17  | `coordenada_y_utm`     | numeric (float64) | 10 (<0.1%)     | 10,802 | 4.47642e+06, 4.47568e+06, 4.4817e+06                                         |
| 18  | `positiva_alcohol`     | text (str)        | 222 (0.5%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 46,913 (99.7%) | 1      | 1                                                                            |

### Numeric columns

| Column             | Min       | 25%       | Median    | Mean         | 75%       | Max       | Std      | Zeros | Negative | IQR outliers |
| ------------------ | --------- | --------- | --------- | ------------ | --------- | --------- | -------- | ----- | -------- | ------------ |
| `cod_distrito`     | 1         | 5         | 10        | 9.90         | 15        | 21        | 5.64     | 0%    | 0%       | 0%           |
| `cod_lesividad`    | 1         | 7         | 14        | 9.92         | 14        | 77        | 4.76     | 0%    | 0%       | <0.1%        |
| `coordenada_x_utm` | 429,245   | 439,917   | 441,834   | 442,143.40   | 444,070   | 454,678   | 3,507.43 | 0%    | 0%       | 2.7%         |
| `coordenada_y_utm` | 4,463,578 | 4,471,817 | 4,474,968 | 4,474,858.99 | 4,477,550 | 4,490,695 | 3,922.88 | 0%    | 0%       | <0.1%        |
| `positiva_droga`   | 1         | 1         | 1         | 1            | 1         | 1         | 0        | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `%d/%m/%Y`      | 2022-01-01       | 2022-12-31       | 364         | 365           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:59 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 13 7.8% · 4 7.4% · 5 7.2% · 15 6.8% · 11 6.1% · 9 5.6% · … +15 more
- **`distrito`** (21): PUENTE DE VALLECAS 7.8% · SALAMANCA 7.4% · CHAMARTÍN 7.2% · CIUDAD LINEAL 6.8% · CARABANCHEL 6.1% · MONCLOA-ARAVACA 5.6% · … +15 more
- **`tipo_accidente`** (13): Colisión fronto-lateral 25.5% · Alcance 22.8% · Colisión lateral 14.7% · Choque contra obstáculo fijo 12.0% · Colisión múltiple 7.0% · Atropello a persona 6.8% · … +7 more
- **`estado_meteorológico`** (7): Despejado 72.3% · Nublado 7.2% · Lluvia débil 6.8% · LLuvia intensa 1.8% · Se desconoce 0.7% · Granizando <0.1% · … +1 more · _missing_ 11.2%
- **`tipo_persona`** (3): Conductor 81.0% · Pasajero 15.5% · Peatón 3.5%
- **`rango_edad`** (18): Desconocido 11.0% · De 25 a 29 años 10.4% · De 40 a 44 años 10.3% · De 30 a 34 años 10.1% · De 45 a 49 años 9.9% · De 35 a 39 años 9.3% · … +12 more
- **`sexo`** (3): Hombre 60.4% · Mujer 28.9% · Desconocido 10.7%
- **`cod_lesividad`** (9): 14 28.6% · 7 13.0% · 2 3.9% · 1 3.0% · 6 2.2% · 5 1.2% · … +3 more · _missing_ 47.1%
- **`lesividad`** (9): Sin asistencia sanitaria 28.6% · Asistencia sanitaria sólo en … 13.0% · Ingreso inferior o igual a 24… 3.9% · Atención en urgencias sin pos… 3.0% · Asistencia sanitaria inmediat… 2.2% · Asistencia sanitaria ambulato… 1.2% · … +3 more · _missing_ 47.1%
- **`positiva_alcohol`** (2): N 96.4% · S 3.1% · _missing_ 0.5%

## 300228-8-accidentes-trafico-detalle-csv.csv

- **Rows × columns:** 32,433 × 19
- **Read with:** `utf-8`
- **Memory in pandas:** 34 MB
- **Fully duplicated rows:** 1,486 (4.6%)
- **Columns with missing values:** 11 of 19

### Flags

_Things to check before cleaning. Each one may be fine; that's for you to decide._

**Constant columns:**

- `positiva_droga`: single value '1.0' in every non-missing row

**Mostly missing (≥50%):**

- `positiva_droga`: 99.7% missing

**Dates stored as text:**

- `fecha`: dates stored as text (format `mixed formats`)
- `hora`: dates stored as text (format `mixed formats`)

**Numbers stored as text:**

- `coordenada_x_utm`: 100% of values are numbers stored as text
- `coordenada_y_utm`: 100% of values are numbers stored as text

**Leading/trailing whitespace:**

- `localizacion`: 9 values have leading/trailing whitespace

**Inconsistent spelling/case:**

- `localizacion`: 2 values differ only by letter case, e.g. 'AUTOV. M-30, KM 31,…' / 'AUTOV. M-30, km 31,…'; 'AUTOV. M-30, tunel …' / 'AUTOV. M-30, TUNEL …'

**Whole numbers stored as float:**

- `cod_distrito`: whole numbers stored as float (because of missing values)
- `cod_lesividad`: whole numbers stored as float (because of missing values)
- `positiva_droga`: whole numbers stored as float (because of missing values)

### Columns

| #   | Column                 | Type              | Missing        | Unique | Most common values                                                           |
| --- | ---------------------- | ----------------- | -------------- | ------ | ---------------------------------------------------------------------------- |
| 1   | `num_expediente`       | text (str)        | –              | 14,172 | 2020S007629, 2020S007552, 2020S005292                                        |
| 2   | `fecha`                | date (text) (str) | –              | 366    | 27/11/2020, 14/02/2020, 19/12/2020                                           |
| 3   | `hora`                 | date (text) (str) | –              | 1,017  | 14:30:00, 14:00:00, 15:30:00                                                 |
| 4   | `localizacion`         | text (str)        | –              | 11,069 | AUTOV. M-30, +01100I, AUTOV. M-30, +00800I, AUTOV. A-2, +00500E              |
| 5   | `numero`               | text (str)        | 2 (<0.1%)      | 706    | 1, 2, 3                                                                      |
| 6   | `cod_distrito`         | numeric (float64) | 2 (<0.1%)      | 21     | 13, 4, 15                                                                    |
| 7   | `distrito`             | text (str)        | 2 (<0.1%)      | 21     | PUENTE DE VALLECAS, SALAMANCA, CIUDAD LINEAL                                 |
| 8   | `tipo_accidente`       | text (str)        | –              | 13     | Colisión fronto-lateral, Alcance, Choque contra obstáculo…                   |
| 9   | `estado_meteorológico` | text (str)        | 3,196 (9.9%)   | 7      | Despejado, Nublado, Lluvia débil                                             |
| 10  | `tipo_vehiculo`        | text (str)        | 137 (0.4%)     | 35     | Turismo, Motocicleta hasta 125cc, Furgoneta                                  |
| 11  | `tipo_persona`         | text (str)        | –              | 3      | Conductor, Pasajero, Peatón                                                  |
| 12  | `rango_edad`           | text (str)        | –              | 18     | Desconocido, De 25 a 29 años, De 40 a 44 años                                |
| 13  | `sexo`                 | text (str)        | –              | 3      | Hombre, Mujer, Desconocido                                                   |
| 14  | `cod_lesividad`        | numeric (float64) | 14,802 (45.6%) | 9      | 14, 7, 2                                                                     |
| 15  | `lesividad`            | text (str)        | 14,802 (45.6%) | 9      | Sin asistencia sanitaria, Asistencia sanitaria só…, Ingreso inferior o igua… |
| 16  | `coordenada_x_utm`     | text (str)        | 2 (<0.1%)      | 8,400  | 439973, 443256, 441349                                                       |
| 17  | `coordenada_y_utm`     | text (str)        | 2 (<0.1%)      | 8,911  | 4474752, 4469499, 4481694                                                    |
| 18  | `positiva_alcohol`     | text (str)        | 102 (0.3%)     | 2      | N, S                                                                         |
| 19  | `positiva_droga`       | numeric (float64) | 32,351 (99.7%) | 1      | 1                                                                            |

### Numeric columns

| Column           | Min | 25% | Median | Mean  | 75% | Max | Std  | Zeros | Negative | IQR outliers |
| ---------------- | --- | --- | ------ | ----- | --- | --- | ---- | ----- | -------- | ------------ |
| `cod_distrito`   | 1   | 5   | 10     | 10.07 | 15  | 21  | 5.62 | 0%    | 0%       | 0%           |
| `cod_lesividad`  | 1   | 7   | 14     | 9.86  | 14  | 77  | 4.79 | 0%    | 0%       | <0.1%        |
| `positiva_droga` | 1   | 1   | 1      | 1     | 1   | 1   | 0    | 0%    | 0%       | 0%           |

### Date/time columns

| Column  | Format          | Earliest         | Latest           | Span (days) | Distinct days | Unparsed |
| ------- | --------------- | ---------------- | ---------------- | ----------- | ------------- | -------- |
| `fecha` | `mixed formats` | 2020-01-01       | 2020-12-31       | 365         | 366           | 0        |
| `hora`  | `mixed formats` | 2026-11-28 00:00 | 2026-11-28 23:59 | 0           | 1             | 0        |

### Value distributions (columns with ≤25 distinct values)

- **`cod_distrito`** (21): 13 8.1% · 4 7.7% · 15 6.6% · 5 6.4% · 11 6.4% · 8 5.5% · … +15 more · _missing_ <0.1%
- **`distrito`** (21): PUENTE DE VALLECAS 8.1% · SALAMANCA 7.7% · CIUDAD LINEAL 6.6% · CHAMARTÍN 6.4% · CARABANCHEL 6.4% · FUENCARRAL-EL PARDO 5.5% · … +15 more · _missing_ <0.1%
- **`tipo_accidente`** (13): Colisión fronto-lateral 24.9% · Alcance 22.5% · Choque contra obstáculo fijo 14.4% · Colisión lateral 13.5% · Colisión múltiple 6.9% · Atropello a persona 6.6% · … +7 more
- **`estado_meteorológico`** (7): Despejado 75.6% · Nublado 6.1% · Lluvia débil 6.0% · Se desconoce 1.5% · LLuvia intensa 1.0% · Granizando <0.1% · … +1 more · _missing_ 9.9%
- **`tipo_persona`** (3): Conductor 81.8% · Pasajero 14.8% · Peatón 3.4%
- **`rango_edad`** (18): Desconocido 12.1% · De 25 a 29 años 10.6% · De 40 a 44 años 10.5% · De 30 a 34 años 10.4% · De 35 a 39 años 10.3% · De 45 a 49 años 9.5% · … +12 more
- **`sexo`** (3): Hombre 60.5% · Mujer 27.7% · Desconocido 11.7%
- **`cod_lesividad`** (9): 14 28.9% · 7 13.4% · 2 4.0% · 1 2.8% · 6 2.5% · 5 1.3% · … +3 more · _missing_ 45.6%
- **`lesividad`** (9): Sin asistencia sanitaria 28.9% · Asistencia sanitaria sólo en … 13.4% · Ingreso inferior o igual a 24… 4.0% · Atención en urgencias sin pos… 2.8% · Asistencia sanitaria inmediat… 2.5% · Asistencia sanitaria ambulato… 1.3% · … +3 more · _missing_ 45.6%
- **`positiva_alcohol`** (2): N 96.6% · S 3.0% · _missing_ 0.3%
