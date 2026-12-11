# Lietuvos elektros biržos kainų veiksnių analizė ir prognozavimas atsižvelgiant į atsinaujinančios energijos ir rinkos įvykių poveikį

**EN:** Analysis and Forecasting of Price Drivers on the Lithuanian Electricity Exchange, Accounting for the Impact of Renewable Energy and Market Events

Autorius: Pijus Urbonas (JNIN23), Klaipėdos universitetas, Informatika (duomenų analitika)
Vadovė: doc. dr. Dalia Baziukė

## Tyrimo tikslas
Išanalizuoti, kaip atsinaujinanti energija, elektros vartojimas, orai ir reikšmingi rinkos įvykiai veikia Lietuvos elektros biržos kainas, ir įvertinti, ar šių veiksnių įtraukimas pagerina kainų prognozę.

## Tyrimo klausimai
- **TK1.** Kurie veiksniai labiausiai susiję su Lietuvos zonos elektros kainomis?
- **TK2.** Kaip Estlink 2 gedimas ir 2025 m. sinchronizacija pakeitė kainų lygį ir svyravimus?
- **TK3.** Ar veiksnių įtraukimas sumažina prognozės paklaidą, palyginti su modeliu tik su istorinėmis kainomis?

## Duomenų šaltiniai
| Šaltinis | Duomenys | Nuoroda |
|---|---|---|
| Elering API (Nord Pool kainos) | LT, LV, EE, FI paros prieš kainos | https://dashboard.elering.ee/api/nps/price |
| Open-Meteo | Valandiniai orų duomenys (Vilnius, Kaunas, Klaipėda) | https://open-meteo.com/en/docs/historical-weather-api |
| ENTSO-E Transparency Platform | Vartojimas, gamyba pagal šaltinį (planuojama) | https://transparency.entsoe.eu/ |

Tikslinis kintamasis: Lietuvos zonos paros prieš rinkos elektros kaina, EUR/MWh.

## Struktūra
- `data/` – neapdoroti (`raw/`) ir paruošti (`processed/`) duomenys
- `notebooks/` – `01` duomenų surinkimas ir paruošimas, `02` tiriamoji analizė (EDA)
- `figures/` – grafikai
- `reports/` – kursinio projekto tarpinė ataskaita (PDF), EDA ataskaita ir rezultatų lentelės

## Paleidimas
```
pip install -r requirements.txt
```
Paleisti `notebooks/01_duomenu_surinkimas_ir_paruosimas.ipynb`, tada `notebooks/02_tiriamoji_analize_EDA.ipynb`.
