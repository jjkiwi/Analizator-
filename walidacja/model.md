# Model przewidywań (H5): raport walidacji

Przeliczono: 2026-12-26T10:51:12+00:00. Dane: 2000-12-12 – 2026-12-25, 70 instrumentów, 335172 wierszy (dzień × instrument).

Regresja logistyczna z karą L2, cechy przyczynowe na zamknięciu dnia, cel: czy cena za h sesji będzie wyższa. Poziom bazowy: częstość wzrostów instrumentu w danych treningowych. Brier skill (BSS) > 0 oznacza lepiej niż baza.

Kryterium (zapisane przed testem): na teście Brier < bazy z p < 0.025 (bootstrap blokowy), dodatni przyrost log loss, średni BSS walk-forward > 0, model na przetasowanych celach BSS ≤ 0.002.

## Horyzont 5 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-08-08 (209902 wierszy), walidacja od 2019-08-08 (50072), test 2022-10-05 – 2026-12-20 (73279); embargo 10 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 73279 | 0.2488 | 0.2497 | 0.0034 | 0.6908 | 0.6927 | 0.528 | 0.528 | 0.533 |
| WF 2010-05-12–2013-03-06 | 33465 | 0.2508 | 0.2498 | -0.0043 | 0.6948 | 0.6927 | 0.505 | 0.509 | 0.520 |
| WF 2013-03-07–2016-01-04 | 38775 | 0.2497 | 0.2513 | 0.0063 | 0.6926 | 0.6958 | 0.528 | 0.523 | 0.496 |
| WF 2016-01-05–2018-09-06 | 37111 | 0.2487 | 0.2479 | -0.0035 | 0.6906 | 0.6890 | 0.536 | 0.528 | 0.517 |
| WF 2018-09-07–2020-09-12 | 31103 | 0.2497 | 0.2493 | -0.0018 | 0.6927 | 0.6923 | 0.531 | 0.528 | 0.523 |
| WF 2020-09-13–2022-09-19 | 32926 | 0.2484 | 0.2504 | 0.0082 | 0.6899 | 0.6943 | 0.545 | 0.535 | 0.507 |

Bootstrap blokowy (blok 20 dni, 2000 losowań): p (Brier) = 0.563, p (log loss) = 0.544. Średni BSS walk-forward: 0.0010. Test przecieku (przetasowane cele): BSS = 0.0016 (OK).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4614 | -0.0073 | 0.495 | 0.507 |
| indices | 17258 | -0.0015 | 0.498 | 0.568 |
| metals | 4256 | 0.0079 | 0.577 | 0.543 |
| stocks | 47151 | 0.0058 | 0.523 | 0.514 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.450 | 0.490 | 7328 |
| 0.476 | 0.519 | 7328 |
| 0.490 | 0.513 | 7328 |
| 0.501 | 0.506 | 7328 |
| 0.510 | 0.522 | 7327 |
| 0.518 | 0.534 | 7328 |
| 0.528 | 0.554 | 7328 |
| 0.542 | 0.559 | 7328 |
| 0.557 | 0.559 | 7328 |
| 0.570 | 0.570 | 7328 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma200_atr | 0.167 | 0.111 | 100% |
| ret_60 | -0.096 | 0.042 | 100% |
| vol_60 | -0.081 | 0.023 | 100% |
| rel_mkt_20 | -0.079 | 0.032 | 100% |
| ret_5 | -0.075 | 0.010 | 100% |
| rsi_14 | 0.069 | 0.024 | 100% |
| trend_12m | 0.069 | 0.011 | 100% |
| rel_mkt_60 | 0.063 | 0.048 | 80% |

## Horyzont 20 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-07-29 (207774 wierszy), walidacja od 2019-07-29 (47971), test 2022-09-23 – 2026-12-05 (72767); embargo 31 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 72767 | 0.2467 | 0.2473 | 0.0024 | 0.6865 | 0.6877 | 0.520 | 0.549 | 0.564 |
| WF 2010-04-15–2013-01-30 | 33019 | 0.2532 | 0.2489 | -0.0173 | 0.6997 | 0.6909 | 0.487 | 0.515 | 0.539 |
| WF 2013-01-31–2015-11-19 | 38414 | 0.2513 | 0.2526 | 0.0054 | 0.6960 | 0.6985 | 0.520 | 0.533 | 0.518 |
| WF 2015-11-20–2018-08-01 | 37217 | 0.2490 | 0.2474 | -0.0064 | 0.6912 | 0.6881 | 0.517 | 0.539 | 0.541 |
| WF 2018-08-02–2020-08-01 | 30807 | 0.2575 | 0.2484 | -0.0365 | 0.7133 | 0.6903 | 0.497 | 0.522 | 0.551 |
| WF 2020-08-02–2022-08-02 | 32157 | 0.2483 | 0.2493 | 0.0040 | 0.6898 | 0.6918 | 0.545 | 0.532 | 0.520 |

Bootstrap blokowy (blok 40 dni, 2000 losowań): p (Brier) = 0.664, p (log loss) = 0.676. Średni BSS walk-forward: -0.0101. Test przecieku (przetasowane cele): BSS = 0.0038 (NIE).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4605 | -0.0152 | 0.446 | 0.466 |
| indices | 17129 | -0.0097 | 0.458 | 0.609 |
| metals | 4228 | 0.0150 | 0.582 | 0.561 |
| stocks | 46805 | 0.0072 | 0.511 | 0.535 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.467 | 0.517 | 7277 |
| 0.493 | 0.565 | 7277 |
| 0.511 | 0.559 | 7276 |
| 0.525 | 0.567 | 7277 |
| 0.536 | 0.545 | 7276 |
| 0.545 | 0.554 | 7277 |
| 0.554 | 0.560 | 7277 |
| 0.566 | 0.595 | 7276 |
| 0.585 | 0.604 | 7277 |
| 0.603 | 0.578 | 7277 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma50_atr | -0.177 | 0.044 | 100% |
| rsi_14 | 0.158 | 0.030 | 100% |
| dist_sma200_atr | 0.108 | 0.029 | 100% |
| trend_12m | 0.101 | 0.022 | 100% |
| rel_mkt_20 | -0.086 | 0.054 | 100% |
| ret_250 | -0.081 | 0.048 | 100% |
| cat_crypto | -0.076 | 0.135 | 40% |
| ret_20 | 0.055 | 0.062 | 80% |

Prognozy modelu to prawdopodobieństwa, nie rekomendacje. Jakość „brak” oznacza, że model nie jest lepszy od samej częstości wzrostów i jego prognozy nie niosą informacji.
