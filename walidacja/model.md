# Model przewidywań (H5): raport walidacji

Przeliczono: 2027-01-02T11:01:49+00:00. Dane: 2000-12-12 – 2027-01-01, 70 instrumentów, 335428 wierszy (dzień × instrument).

Regresja logistyczna z karą L2, cechy przyczynowe na zamknięciu dnia, cel: czy cena za h sesji będzie wyższa. Poziom bazowy: częstość wzrostów instrumentu w danych treningowych. Brier skill (BSS) > 0 oznacza lepiej niż baza.

Kryterium (zapisane przed testem): na teście Brier < bazy z p < 0.025 (bootstrap blokowy), dodatni przyrost log loss, średni BSS walk-forward > 0, model na przetasowanych celach BSS ≤ 0.002.

## Horyzont 5 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-08-13 (210195 wierszy), walidacja od 2019-08-13 (50159), test 2022-10-10 – 2026-12-27 (73331); embargo 10 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 73331 | 0.2489 | 0.2497 | 0.0032 | 0.6909 | 0.6927 | 0.528 | 0.528 | 0.534 |
| WF 2010-05-14–2013-03-11 | 33537 | 0.2508 | 0.2497 | -0.0044 | 0.6947 | 0.6925 | 0.505 | 0.510 | 0.520 |
| WF 2013-03-12–2016-01-07 | 38755 | 0.2498 | 0.2514 | 0.0064 | 0.6927 | 0.6959 | 0.528 | 0.522 | 0.495 |
| WF 2016-01-08–2018-09-10 | 37095 | 0.2486 | 0.2477 | -0.0036 | 0.6904 | 0.6887 | 0.537 | 0.530 | 0.518 |
| WF 2018-09-11–2020-09-16 | 31165 | 0.2497 | 0.2494 | -0.0013 | 0.6927 | 0.6926 | 0.530 | 0.526 | 0.521 |
| WF 2020-09-17–2022-09-24 | 33011 | 0.2483 | 0.2505 | 0.0089 | 0.6897 | 0.6944 | 0.548 | 0.536 | 0.506 |

Bootstrap blokowy (blok 20 dni, 2000 losowań): p (Brier) = 0.634, p (log loss) = 0.604. Średni BSS walk-forward: 0.0012. Test przecieku (przetasowane cele): BSS = 0.0016 (OK).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4620 | -0.0077 | 0.494 | 0.510 |
| indices | 17276 | -0.0017 | 0.497 | 0.570 |
| metals | 4264 | 0.0077 | 0.574 | 0.543 |
| stocks | 47171 | 0.0057 | 0.523 | 0.514 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.450 | 0.492 | 7333 |
| 0.475 | 0.520 | 7333 |
| 0.490 | 0.514 | 7333 |
| 0.501 | 0.507 | 7333 |
| 0.510 | 0.525 | 7333 |
| 0.518 | 0.536 | 7333 |
| 0.528 | 0.554 | 7333 |
| 0.543 | 0.561 | 7333 |
| 0.557 | 0.559 | 7333 |
| 0.571 | 0.571 | 7334 |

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
| rel_mkt_60 | 0.063 | 0.047 | 80% |

## Horyzont 20 sesji: NIE PRZESZEDŁ (jakość: brak)

Podział: trening do 2019-08-03 (207954 wierszy), walidacja od 2019-08-03 (47945), test 2022-09-28 – 2026-12-12 (72820); embargo 31 dni. Wybrane C = 0.01.

| Zbiór | n | Brier | Brier bazy | BSS | log loss | log loss bazy | AUC | trafność | wzrosty |
|---|---|---|---|---|---|---|---|---|---|
| test | 72820 | 0.2466 | 0.2473 | 0.0029 | 0.6864 | 0.6878 | 0.521 | 0.550 | 0.565 |
| WF 2010-04-19–2013-02-04 | 33070 | 0.2531 | 0.2488 | -0.0174 | 0.6995 | 0.6907 | 0.488 | 0.516 | 0.540 |
| WF 2013-02-05–2015-11-24 | 38438 | 0.2514 | 0.2527 | 0.0053 | 0.6963 | 0.6987 | 0.521 | 0.532 | 0.517 |
| WF 2015-11-25–2018-08-05 | 37176 | 0.2489 | 0.2473 | -0.0065 | 0.6910 | 0.6878 | 0.518 | 0.540 | 0.542 |
| WF 2018-08-06–2020-08-05 | 30869 | 0.2571 | 0.2483 | -0.0355 | 0.7116 | 0.6900 | 0.497 | 0.522 | 0.551 |
| WF 2020-08-06–2022-08-07 | 32242 | 0.2483 | 0.2494 | 0.0045 | 0.6898 | 0.6920 | 0.545 | 0.532 | 0.521 |

Bootstrap blokowy (blok 40 dni, 2000 losowań): p (Brier) = 0.538, p (log loss) = 0.553. Średni BSS walk-forward: -0.0099. Test przecieku (przetasowane cele): BSS = 0.0038 (NIE).

Wynik per kategoria (test):

| Kategoria | n | BSS | AUC | trafność |
|---|---|---|---|---|
| crypto | 4611 | -0.0132 | 0.447 | 0.468 |
| indices | 17148 | -0.0088 | 0.460 | 0.609 |
| metals | 4236 | 0.0155 | 0.584 | 0.559 |
| stocks | 46825 | 0.0074 | 0.511 | 0.536 |

Kalibracja (test, przedziały kwantylowe prognozy):

| średnia prognoza | zaobserwowana częstość | n |
|---|---|---|
| 0.467 | 0.517 | 7282 |
| 0.493 | 0.566 | 7282 |
| 0.511 | 0.558 | 7282 |
| 0.525 | 0.567 | 7282 |
| 0.536 | 0.544 | 7282 |
| 0.545 | 0.552 | 7282 |
| 0.554 | 0.560 | 7282 |
| 0.566 | 0.596 | 7282 |
| 0.585 | 0.605 | 7282 |
| 0.603 | 0.580 | 7282 |

Najsilniejsze współczynniki (skala standaryzowana, średnia z okien walk-forward):

| cecha | średnia | odch. std | zgodność znaku |
|---|---|---|---|
| dist_sma50_atr | -0.178 | 0.045 | 100% |
| rsi_14 | 0.159 | 0.031 | 100% |
| dist_sma200_atr | 0.107 | 0.030 | 100% |
| trend_12m | 0.101 | 0.022 | 100% |
| rel_mkt_20 | -0.085 | 0.052 | 100% |
| ret_250 | -0.080 | 0.047 | 100% |
| cat_crypto | -0.072 | 0.127 | 40% |
| ret_20 | 0.054 | 0.058 | 80% |

Prognozy modelu to prawdopodobieństwa, nie rekomendacje. Jakość „brak” oznacza, że model nie jest lepszy od samej częstości wzrostów i jego prognozy nie niosą informacji.
