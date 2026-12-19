### Punkt odniesienia (wszystkie sygnaly, bez filtra)

| Interwał | Strategia | Odkrywcza: n | Odkrywcza: śr. R | Potwierdzająca: n | Potwierdzająca: śr. R | Granica prób |
|---|---|---|---|---|---|---|
| 1d | donchian_breakout | 3978 | -0.031 | 2449 | -0.068 | 2017-04-12 |
| 1d | mean_reversion | 1739 | -0.149 | 1513 | -0.120 | 2017-04-12 |
| 1d | trend_pullback | 2773 | -0.022 | 1698 | -0.067 | 2017-04-12 |
| 1h | donchian_breakout | 5560 | -0.105 | 3233 | -0.195 | 2025-12-29 |
| 1h | mean_reversion | 2403 | -0.185 | 1858 | -0.115 | 2025-12-29 |
| 1h | trend_pullback | 3149 | -0.171 | 2323 | -0.123 | 2025-12-29 |
| 4h | donchian_breakout | 1339 | -0.009 | 721 | -0.163 | 2026-03-23 |
| 4h | mean_reversion | 564 | -0.223 | 473 | -0.114 | 2026-03-23 |
| 4h | trend_pullback | 747 | +0.007 | 573 | -0.231 | 2026-03-23 |

Filtrów z wystarczającą próbą: 297. Kandydatów na próbie odkrywczej: 5 (z samego przypadku spodziewane ok. 7). Potwierdzonych na próbie niewidzianej: 1 (z samego przypadku spodziewane ok. 0.2).

### Kandydaci i ich wynik na próbie potwierdzającej

| Int. | Strategia | Zakres | Cecha = wartość | Odkr.: n | Odkr.: śr. R | Odkr.: t | Potw.: n | Potw.: śr. R | Potw.: t | Wynik |
|---|---|---|---|---|---|---|---|---|---|---|
| 1d | donchian_breakout | stocks | vol = niska | 531 | +0.205 | 2.5 | 497 | +0.186 | 2.0 | POTWIERDZONY |
| 4h | donchian_breakout | crypto | d1_trend = zgodny | 490 | +0.149 | 2.0 | 47 | +0.343 | 1.4 | za mała próba |
| 4h | donchian_breakout | crypto | vol = niska | 266 | +0.256 | 2.5 | 22 | -0.459 | -1.5 | za mała próba |
| 4h | donchian_breakout | wszystkie | vol = niska | 372 | +0.178 | 2.1 | 221 | -0.212 | -2.1 | nie utrzymał się |
| 4h | trend_pullback | wszystkie | session = usa | 271 | +0.162 | 2.0 | 240 | -0.264 | -3.3 | nie utrzymał się |
