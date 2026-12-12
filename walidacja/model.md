# Model przewidywań (H5): raport walidacji

Przeliczono: 2026-12-12T19:06:53+00:00. Dane: 2000-12-12 – 2026-12-11, 70 instrumentów, 334545 wierszy (dzień × instrument).

Regresja logistyczna z karą L2, cechy przyczynowe na zamknięciu dnia, cel: czy cena za h sesji będzie wyższa. Poziom bazowy: częstość wzrostów instrumentu w danych treningowych. Brier skill (BSS) > 0 oznacza lepiej niż baza.

Kryterium (zapisane przed testem): na teście Brier < bazy z p < 0.025 (bootstrap blokowy), dodatni przyrost log loss, średni BSS walk-forward > 0, model na przetasowanych celach BSS ≤ 0.002.

## Horyzont 5 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-07-30 (209599 wierszy), walidacja od 2019-07-30 (49890), test 2022-09-23 – 2026-12-06 (73190); embargo 10 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 73190 | 0.2488 | 0.2496 | 0.0032 | 0.6908 | 0.6926 | 0.528 | 0.529 | 0.533 |
| WF 2010-05-06–2013-02-27 | 33377 | 0.2510 | 0.2499 | -0.0045 | 0.6952 | 0.6930 | 0.503 | 0.507 | 0.518 |
| WF 2013-02-28–2015-12-23 | 38700 | 0.2496 | 0.2512 | 0.0061 | 0.6924 | 0.6955 | 0.527 | 0.524 | 0.500 |
| WF 2015-12-24–2018-08-29 | 37108 | 0.2487 | 0.2482 | -0.0020 | 0.6905 | 0.6897 | 0.537 | 0.529 | 0.517 |
| WF 2018-08-30–2020-09-02 | 31029 | 0.2499 | 0.2493 | -0.0023 | 0.6930 | 0.6924 | 0.530 | 0.526 | 0.520 |
| WF 2020-09-03–2022-09-07 | 32741 | 0.2485 | 0.2494 | 0.0039 | 0.6900 | 0.6922 | 0.544 | 0.534 | 0.511 |

Bootstrap blokowy (blok 20 dni, 2000 losowań): p (Brier) = 0.560, p (log loss) = 0.528. Średni BSS walk-forward: 0.0002. Test przecieku (przetasowane cele): BSS = 0.0012 (OK).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4608 | -0.0080 | 0.494 | 0.510 |
| indices | 17224 | -0.0016 | 0.497 | 0.570 |
| metals | 4244 | 0.0071 | 0.573 | 0.545 |
| stocks | 47114 | 0.0056 | 0.523 | 0.514 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.451 | 0.488 | 7319 |
| 0.476 | 0.520 | 7319 |
| 0.490 | 0.513 | 7319 |
| 0.501 | 0.503 | 7319 |
| 0.510 | 0.522 | 7319 |
| 0.518 | 0.531 | 7319 |
| 0.528 | 0.558 | 7319 |
| 0.542 | 0.561 | 7319 |
| 0.557 | 0.561 | 7319 |
| 0.570 | 0.567 | 7319 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma200_atr | 0.165 | 0.111 | 100% |
| ret_60 | -0.096 | 0.043 | 100% |
| vol_60 | -0.081 | 0.022 | 100% |
| rel_mkt_20 | -0.080 | 0.032 | 100% |
| ret_5 | -0.075 | 0.010 | 100% |
| rsi_14 | 0.069 | 0.023 | 100% |
| trend_12m | 0.068 | 0.011 | 100% |
| rel_mkt_60 | 0.062 | 0.049 | 80% |

## Horyzont 20 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-07-20 (207357 wierszy), walidacja od 2019-07-20 (47767), test 2022-09-11 – 2026-11-21 (72737); embargo 31 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 72737 | 0.2467 | 0.2476 | 0.0035 | 0.6865 | 0.6883 | 0.523 | 0.549 | 0.562 |
| WF 2010-04-08–2013-01-22 | 32941 | 0.2533 | 0.2491 | -0.0172 | 0.7000 | 0.6913 | 0.488 | 0.511 | 0.536 |
| WF 2013-01-23–2015-11-09 | 38275 | 0.2512 | 0.2525 | 0.0052 | 0.6959 | 0.6982 | 0.516 | 0.536 | 0.522 |
| WF 2015-11-10–2018-07-23 | 37241 | 0.2490 | 0.2476 | -0.0055 | 0.6912 | 0.6886 | 0.520 | 0.539 | 0.538 |
| WF 2018-07-24–2020-07-21 | 30731 | 0.2564 | 0.2488 | -0.0307 | 0.7093 | 0.6911 | 0.494 | 0.519 | 0.548 |
| WF 2020-07-22–2022-07-21 | 32134 | 0.2483 | 0.2494 | 0.0042 | 0.6898 | 0.6919 | 0.547 | 0.533 | 0.518 |

Bootstrap blokowy (blok 40 dni, 2000 losowań): p (Brier) = 0.607, p (log loss) = 0.609. Średni BSS walk-forward: -0.0088. Test przecieku (przetasowane cele): BSS = 0.0040 (NIE).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4599 | -0.0144 | 0.446 | 0.469 |
| indices | 17109 | -0.0080 | 0.465 | 0.606 |
| metals | 4220 | 0.0163 | 0.585 | 0.562 |
| stocks | 46809 | 0.0081 | 0.513 | 0.534 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.466 | 0.511 | 7274 |
| 0.491 | 0.559 | 7274 |
| 0.510 | 0.556 | 7273 |
| 0.524 | 0.565 | 7274 |
| 0.536 | 0.546 | 7273 |
| 0.545 | 0.555 | 7274 |
| 0.553 | 0.557 | 7274 |
| 0.566 | 0.590 | 7273 |
| 0.585 | 0.609 | 7274 |
| 0.603 | 0.578 | 7274 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma50_atr | -0.177 | 0.044 | 100% |
| rsi_14 | 0.159 | 0.029 | 100% |
| dist_sma200_atr | 0.108 | 0.029 | 100% |
| trend_12m | 0.102 | 0.022 | 100% |
| rel_mkt_20 | -0.088 | 0.057 | 100% |
| ret_250 | -0.082 | 0.049 | 100% |
| cat_crypto | -0.067 | 0.119 | 40% |
| ret_20 | 0.057 | 0.065 | 80% |

Prognozy modelu to prawdopodobieństwa, nie rekomendacje. Jakość „brak” oznacza, że model nie jest lepszy od samej częstości wzrostów i jego prognozy nie niosą informacji.
