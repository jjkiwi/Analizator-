### Punkt odniesienia (wszystkie sygnaly, bez filtra)

| Interwał | Strategia | Odkrywcza: n | Odkrywcza: śr. R | Potwierdzająca: n | Potwierdzająca: śr. R | Granica prób |
|---|---|---|---|---|---|---|
| 1d | donchian_breakout | 3978 | -0.031 | 2449 | -0.068 | 2017-04-12 |
| 1d | mean_reversion | 1739 | -0.149 | 1513 | -0.120 | 2017-04-12 |
| 1d | trend_pullback | 2773 | -0.022 | 1698 | -0.067 | 2017-04-12 |
| 1h | donchian_breakout | 5514 | -0.103 | 3223 | -0.195 | 2025-12-22 |
| 1h | mean_reversion | 2384 | -0.189 | 1842 | -0.110 | 2025-12-22 |
| 1h | trend_pullback | 3134 | -0.170 | 2295 | -0.120 | 2025-12-22 |
| 4h | donchian_breakout | 1336 | -0.006 | 717 | -0.169 | 2026-03-23 |
| 4h | mean_reversion | 562 | -0.230 | 471 | -0.109 | 2026-03-23 |
| 4h | trend_pullback | 745 | +0.007 | 575 | -0.230 | 2026-03-23 |

Filtrów z wystarczającą próbą: 321. Kandydatów na próbie odkrywczej: 5 (z samego przypadku spodziewane ok. 8). Potwierdzonych na próbie niewidzianej: 1 (z samego przypadku spodziewane ok. 0.2).

### Kandydaci i ich wynik na próbie potwierdzającej

| Int. | Strategia | Zakres | Cecha = wartość | Odkr.: n | Odkr.: śr. R | Odkr.: t | Potw.: n | Potw.: śr. R | Potw.: t | Wynik |
|---|---|---|---|---|---|---|---|---|---|---|
| 1d | donchian_breakout | stocks | vol = niska | 531 | +0.205 | 2.5 | 497 | +0.186 | 2.0 | POTWIERDZONY |
| 4h | donchian_breakout | crypto | d1_trend = zgodny | 490 | +0.149 | 2.0 | 47 | +0.343 | 1.4 | za mała próba |
| 4h | donchian_breakout | crypto | vol = niska | 266 | +0.256 | 2.5 | 22 | -0.459 | -1.5 | za mała próba |
| 4h | donchian_breakout | wszystkie | vol = niska | 372 | +0.178 | 2.1 | 219 | -0.204 | -2.0 | nie utrzymał się |
| 4h | trend_pullback | wszystkie | session = usa | 271 | +0.162 | 2.0 | 240 | -0.264 | -3.3 | nie utrzymał się |
