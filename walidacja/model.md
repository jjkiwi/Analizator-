# Model przewidywań (H5): raport walidacji

Przeliczono: 2026-12-19T09:59:25+00:00. Dane: 2000-12-12 – 2026-12-18, 70 instrumentów, 334910 wierszy (dzień × instrument).

Regresja logistyczna z karą L2, cechy przyczynowe na zamknięciu dnia, cel: czy cena za h sesji będzie wyższa. Poziom bazowy: częstość wzrostów instrumentu w danych treningowych. Brier skill (BSS) > 0 oznacza lepiej niż baza.

Kryterium (zapisane przed testem): na teście Brier < bazy z p < 0.025 (bootstrap blokowy), dodatni przyrost log loss, średni BSS walk-forward > 0, model na przetasowanych celach BSS ≤ 0.002.

## Horyzont 5 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-08-03 (209721 wierszy), walidacja od 2019-08-03 (49926), test 2022-09-29 – 2026-12-13 (73286); embargo 10 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 73286 | 0.2489 | 0.2497 | 0.0033 | 0.6909 | 0.6928 | 0.527 | 0.528 | 0.532 |
| WF 2010-05-10–2013-03-01 | 33395 | 0.2510 | 0.2499 | -0.0045 | 0.6952 | 0.6930 | 0.504 | 0.508 | 0.518 |
| WF 2013-03-04–2015-12-28 | 38723 | 0.2497 | 0.2512 | 0.0062 | 0.6925 | 0.6956 | 0.527 | 0.523 | 0.499 |
| WF 2015-12-29–2018-09-02 | 37101 | 0.2487 | 0.2480 | -0.0027 | 0.6906 | 0.6894 | 0.537 | 0.529 | 0.516 |
| WF 2018-09-03–2020-09-07 | 31079 | 0.2499 | 0.2493 | -0.0024 | 0.6930 | 0.6923 | 0.530 | 0.527 | 0.521 |
| WF 2020-09-08–2022-09-13 | 32841 | 0.2485 | 0.2495 | 0.0040 | 0.6901 | 0.6923 | 0.543 | 0.534 | 0.511 |

Bootstrap blokowy (blok 20 dni, 2000 losowań): p (Brier) = 0.590, p (log loss) = 0.549. Średni BSS walk-forward: 0.0001. Test przecieku (przetasowane cele): BSS = 0.0019 (OK).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4611 | -0.0079 | 0.494 | 0.509 |
| indices | 17251 | -0.0016 | 0.496 | 0.568 |
| metals | 4252 | 0.0076 | 0.577 | 0.541 |
| stocks | 47172 | 0.0057 | 0.523 | 0.514 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.452 | 0.489 | 7329 |
| 0.476 | 0.520 | 7328 |
| 0.490 | 0.512 | 7329 |
| 0.501 | 0.505 | 7328 |
| 0.510 | 0.519 | 7329 |
| 0.518 | 0.532 | 7328 |
| 0.528 | 0.556 | 7329 |
| 0.542 | 0.558 | 7328 |
| 0.557 | 0.560 | 7329 |
| 0.570 | 0.566 | 7329 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma200_atr | 0.166 | 0.110 | 100% |
| ret_60 | -0.096 | 0.042 | 100% |
| vol_60 | -0.081 | 0.022 | 100% |
| rel_mkt_20 | -0.080 | 0.032 | 100% |
| ret_5 | -0.075 | 0.010 | 100% |
| rsi_14 | 0.069 | 0.024 | 100% |
| trend_12m | 0.068 | 0.011 | 100% |
| rel_mkt_60 | 0.063 | 0.048 | 80% |

## Horyzont 20 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-07-25 (207538 wierszy), walidacja od 2019-07-25 (47823), test 2022-09-17 – 2026-11-28 (72770); embargo 31 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 72770 | 0.2468 | 0.2474 | 0.0025 | 0.6867 | 0.6880 | 0.520 | 0.549 | 0.563 |
| WF 2010-04-13–2013-01-28 | 33019 | 0.2533 | 0.2490 | -0.0172 | 0.6998 | 0.6911 | 0.488 | 0.514 | 0.538 |
| WF 2013-01-29–2015-11-16 | 38338 | 0.2512 | 0.2526 | 0.0053 | 0.6960 | 0.6983 | 0.519 | 0.534 | 0.520 |
| WF 2015-11-17–2018-07-28 | 37205 | 0.2490 | 0.2475 | -0.0062 | 0.6913 | 0.6882 | 0.518 | 0.539 | 0.540 |
| WF 2018-07-29–2020-07-27 | 30739 | 0.2571 | 0.2486 | -0.0339 | 0.7116 | 0.6907 | 0.496 | 0.520 | 0.549 |
| WF 2020-07-28–2022-07-27 | 32129 | 0.2483 | 0.2492 | 0.0036 | 0.6898 | 0.6916 | 0.545 | 0.533 | 0.521 |

Bootstrap blokowy (blok 40 dni, 2000 losowań): p (Brier) = 0.711, p (log loss) = 0.719. Średni BSS walk-forward: -0.0097. Test przecieku (przetasowane cele): BSS = 0.0031 (NIE).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4602 | -0.0161 | 0.445 | 0.465 |
| indices | 17120 | -0.0095 | 0.459 | 0.607 |
| metals | 4224 | 0.0157 | 0.584 | 0.562 |
| stocks | 46824 | 0.0073 | 0.512 | 0.534 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.467 | 0.515 | 7277 |
| 0.492 | 0.564 | 7277 |
| 0.511 | 0.559 | 7277 |
| 0.525 | 0.563 | 7277 |
| 0.536 | 0.543 | 7277 |
| 0.545 | 0.556 | 7277 |
| 0.554 | 0.557 | 7277 |
| 0.566 | 0.595 | 7277 |
| 0.585 | 0.605 | 7277 |
| 0.603 | 0.576 | 7277 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma50_atr | -0.177 | 0.044 | 100% |
| rsi_14 | 0.158 | 0.030 | 100% |
| dist_sma200_atr | 0.108 | 0.029 | 100% |
| trend_12m | 0.101 | 0.022 | 100% |
| rel_mkt_20 | -0.086 | 0.054 | 100% |
| ret_250 | -0.081 | 0.048 | 100% |
| cat_crypto | -0.072 | 0.128 | 40% |
| ret_20 | 0.055 | 0.062 | 80% |

Prognozy modelu to prawdopodobieństwa, nie rekomendacje. Jakość „brak” oznacza, że model nie jest lepszy od samej częstości wzrostów i jego prognozy nie niosą informacji.
