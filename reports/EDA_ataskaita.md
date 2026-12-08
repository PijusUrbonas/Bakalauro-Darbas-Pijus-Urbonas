# EDA ataskaita: Lietuvos zonos elektros kainos

Laikotarpis: 2019-01-01 – 2026-12-01  69 384 valandų.

## 1. Kainų lygis pagal metus

|   year |   vidurkis |   mediana |    std |    min |     max |   valandų |   neigiamų_% |
|-------:|-----------:|----------:|-------:|-------:|--------:|----------:|-------------:|
|   2019 |      45.79 |     43.95 |  16.34 |   0    |  200.03 |      8758 |         0    |
|   2020 |      34.04 |     33.03 |  20.91 |  -1.73 |  255.03 |      8784 |         0.06 |
|   2021 |      90.45 |     75.41 |  70.26 |  -1.41 | 1000.07 |      8760 |         0.06 |
|   2022 |     230.24 |    197.35 | 154.61 |  -0.04 | 4000    |      8760 |         0.02 |
|   2023 |      94.44 |     93.78 |  54.88 | -56.55 |  777.18 |      8760 |         1.14 |
|   2024 |      87.34 |     82.38 |  71.8  | -19.96 | 1478.91 |      8784 |         2.12 |
|   2025 |      85.3  |     78.08 |  73.33 | -23.58 | 1000.1  |      8760 |         2.05 |
|   2026 |     111.51 |    102.68 |  89.17 | -13.55 |  634.92 |      8018 |         0.9  |

Brangiausi metai pagal vidurkį: 2022 (230.2 EUR/MWh); pigiausi: 2020 (34.0 EUR/MWh).

## 2. Ryšys su orais ir kalendoriumi (Spirmeno ρ su kaina)

- Vėjas 100 m (Klaipėda): -0.26
- Vėjas 100 m (vidurkis): -0.26
- Savaitgalis: -0.20
- Temperatūra: -0.08
- Saulės spinduliuotė: +0.01
- Debesuotumas: +0.06
- Valanda: +0.18

Stipriausias neigiamas ryšys: Vėjas 100 m (Klaipėda) (ρ = -0.26); stipriausias teigiamas: Valanda (ρ = +0.18).

## 3. Iki ir po sinchronizacijos (2025-02-09)

- Mediana iki: 66.6 EUR/MWh, po: 87.0 EUR/MWh.
- Valandinių kainų std iki: 101.2, po: 83.5.

## 4. Rinkos įvykiai (60 d. langai)

| įvykis             | data       |   mediana prieš |   mediana po |   paros std prieš |   paros std po |   Mann–Whitney p |
|:-------------------|:-----------|----------------:|-------------:|------------------:|---------------:|-----------------:|
| Estlink 2 gedimas  | 2024-12-25 |            89.2 |        106   |              43.8 |           46.5 |          2.1e-11 |
| Sinchronizacija    | 2025-02-09 |            86.5 |        104.1 |              43.8 |           57.7 |          3.4e-10 |
| Estlink 2 grąžinta | 2025-06-20 |            66.1 |         39.9 |              46.1 |           31.3 |          1.4e-21 |
| 15 min. intervalai | 2025-10-01 |            81.2 |         93.4 |              48.9 |           58.2 |          1.1e-17 |

## 5. Išskirtys ir neigiamos kainos

|   year |   išskirčių_valandų |   neigiamų_valandų |
|-------:|--------------------:|-------------------:|
|   2019 |                  24 |                  0 |
|   2020 |                  42 |                  5 |
|   2021 |                 229 |                  5 |
|   2022 |                   6 |                  2 |
|   2023 |                  27 |                100 |
|   2024 |                  78 |                186 |
|   2025 |                  44 |                180 |
|   2026 |                  14 |                 72 |

## Grafikai

![eda_01_kainu_dinamika](../figures/eda_01_kainu_dinamika.png)
![eda_02_skirstinys](../figures/eda_02_skirstinys.png)
![eda_03_sezoniskumas](../figures/eda_03_sezoniskumas.png)
![eda_04_menesiai](../figures/eda_04_menesiai.png)
![eda_05_koreliacijos_ir_vejas](../figures/eda_05_koreliacijos_ir_vejas.png)
![eda_06_ivykiai](../figures/eda_06_ivykiai.png)
![eda_07_kainu_skirtumai](../figures/eda_07_kainu_skirtumai.png)