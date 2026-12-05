# Model przewidywań (H5): raport walidacji

Przeliczono: 2026-12-05T12:46:51+00:00. Dane: 2000-12-12 – 2026-12-04, 70 instrumentów, 334180 wierszy (dzień × instrument).

Regresja logistyczna z karą L2, cechy przyczynowe na zamknięciu dnia, cel: czy cena za h sesji będzie wyższa. Poziom bazowy: częstość wzrostów instrumentu w danych treningowych. Brier skill (BSS) > 0 oznacza lepiej niż baza.

Kryterium (zapisane przed testem): na teście Brier < bazy z p < 0.025 (bootstrap blokowy), dodatni przyrost log loss, średni BSS walk-forward > 0, model na przetasowanych celach BSS ≤ 0.002.

## Horyzont 5 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-07-25 (209305 wierszy), walidacja od 2019-07-25 (49868), test 2022-09-18 – 2026-11-29 (73087); embargo 10 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 73087 | 0.2488 | 0.2497 | 0.0035 | 0.6908 | 0.6927 | 0.529 | 0.529 | 0.532 |
| WF 2010-05-04–2013-02-22 | 33306 | 0.2510 | 0.2499 | -0.0045 | 0.6952 | 0.6930 | 0.503 | 0.507 | 0.518 |
| WF 2013-02-25–2015-12-17 | 38640 | 0.2496 | 0.2512 | 0.0065 | 0.6923 | 0.6956 | 0.528 | 0.524 | 0.499 |
| WF 2015-12-18–2018-08-25 | 37150 | 0.2487 | 0.2482 | -0.0018 | 0.6905 | 0.6899 | 0.536 | 0.529 | 0.519 |
| WF 2018-08-26–2020-08-28 | 31021 | 0.2500 | 0.2494 | -0.0026 | 0.6932 | 0.6925 | 0.529 | 0.526 | 0.520 |
| WF 2020-08-29–2022-09-02 | 32719 | 0.2485 | 0.2495 | 0.0039 | 0.6902 | 0.6923 | 0.544 | 0.533 | 0.507 |

Bootstrap blokowy (blok 20 dni, 2000 losowań): p (Brier) = 0.516, p (log loss) = 0.471. Średni BSS walk-forward: 0.0003. Test przecieku (przetasowane cele): BSS = 0.0020 (OK).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4602 | -0.0076 | 0.492 | 0.512 |
| indices | 17195 | -0.0012 | 0.500 | 0.569 |
| metals | 4236 | 0.0075 | 0.575 | 0.545 |
| stocks | 47054 | 0.0059 | 0.524 | 0.514 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.451 | 0.487 | 7309 |
| 0.476 | 0.518 | 7309 |
| 0.490 | 0.513 | 7308 |
| 0.501 | 0.502 | 7309 |
| 0.510 | 0.523 | 7308 |
| 0.518 | 0.533 | 7309 |
| 0.528 | 0.553 | 7309 |
| 0.542 | 0.562 | 7308 |
| 0.557 | 0.561 | 7309 |
| 0.570 | 0.569 | 7309 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma200_atr | 0.165 | 0.111 | 100% |
| ret_60 | -0.094 | 0.042 | 100% |
| vol_60 | -0.081 | 0.022 | 100% |
| rel_mkt_20 | -0.079 | 0.032 | 100% |
| ret_5 | -0.075 | 0.010 | 100% |
| rsi_14 | 0.069 | 0.022 | 100% |
| trend_12m | 0.068 | 0.011 | 100% |
| rel_mkt_60 | 0.060 | 0.048 | 80% |

## Horyzont 20 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-07-16 (207235 wierszy), walidacja od 2019-07-16 (47799), test 2022-09-06 – 2026-11-14 (72639); embargo 31 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 72639 | 0.2466 | 0.2476 | 0.0040 | 0.6863 | 0.6884 | 0.524 | 0.549 | 0.563 |
| WF 2010-04-06–2013-01-17 | 32903 | 0.2534 | 0.2492 | -0.0171 | 0.7002 | 0.6915 | 0.488 | 0.511 | 0.535 |
| WF 2013-01-18–2015-11-04 | 38236 | 0.2512 | 0.2525 | 0.0050 | 0.6959 | 0.6981 | 0.513 | 0.536 | 0.523 |
| WF 2015-11-05–2018-07-19 | 37283 | 0.2490 | 0.2477 | -0.0050 | 0.6912 | 0.6888 | 0.521 | 0.539 | 0.538 |
| WF 2018-07-20–2020-07-17 | 30727 | 0.2559 | 0.2489 | -0.0281 | 0.7075 | 0.6912 | 0.494 | 0.518 | 0.548 |
| WF 2020-07-18–2022-07-16 | 32054 | 0.2483 | 0.2495 | 0.0047 | 0.6897 | 0.6921 | 0.549 | 0.534 | 0.517 |

Bootstrap blokowy (blok 40 dni, 2000 losowań): p (Brier) = 0.593, p (log loss) = 0.605. Średni BSS walk-forward: -0.0081. Test przecieku (przetasowane cele): BSS = 0.0044 (NIE).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4593 | -0.0143 | 0.448 | 0.473 |
| indices | 17083 | -0.0072 | 0.470 | 0.606 |
| metals | 4212 | 0.0156 | 0.581 | 0.564 |
| stocks | 46751 | 0.0087 | 0.514 | 0.535 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.465 | 0.509 | 7264 |
| 0.491 | 0.560 | 7264 |
| 0.509 | 0.554 | 7264 |
| 0.524 | 0.566 | 7264 |
| 0.536 | 0.545 | 7263 |
| 0.545 | 0.557 | 7264 |
| 0.553 | 0.559 | 7264 |
| 0.566 | 0.587 | 7264 |
| 0.585 | 0.610 | 7264 |
| 0.603 | 0.581 | 7264 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma50_atr | -0.177 | 0.043 | 100% |
| rsi_14 | 0.159 | 0.027 | 100% |
| dist_sma200_atr | 0.109 | 0.029 | 100% |
| trend_12m | 0.102 | 0.022 | 100% |
| rel_mkt_20 | -0.089 | 0.057 | 100% |
| ret_250 | -0.082 | 0.049 | 100% |
| cat_crypto | -0.063 | 0.112 | 40% |
| ret_20 | 0.058 | 0.065 | 80% |

Prognozy modelu to prawdopodobieństwa, nie rekomendacje. Jakość „brak” oznacza, że model nie jest lepszy od samej częstości wzrostów i jego prognozy nie niosą informacji.
