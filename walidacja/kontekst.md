### Punkt odniesienia (wszystkie sygnaly, bez filtra)

| Interwał | Strategia | Odkrywcza: n | Odkrywcza: śr. R | Potwierdzająca: n | Potwierdzająca: śr. R | Granica prób |
|---|---|---|---|---|---|---|
| 1d | donchian_breakout | 3978 | -0.031 | 2449 | -0.068 | 2017-04-12 |
| 1d | mean_reversion | 1739 | -0.149 | 1513 | -0.120 | 2017-04-12 |
| 1d | trend_pullback | 2773 | -0.022 | 1698 | -0.067 | 2017-04-12 |
| 1h | donchian_breakout | 5497 | -0.105 | 3202 | -0.187 | 2025-12-19 |
| 1h | mean_reversion | 2365 | -0.190 | 1842 | -0.107 | 2025-12-19 |
| 1h | trend_pullback | 3124 | -0.170 | 2280 | -0.122 | 2025-12-19 |
| 4h | donchian_breakout | 1319 | -0.007 | 720 | -0.163 | 2026-03-18 |
| 4h | mean_reversion | 560 | -0.225 | 467 | -0.115 | 2026-03-18 |
| 4h | trend_pullback | 738 | +0.007 | 565 | -0.228 | 2026-03-18 |

Filtrów z wystarczającą próbą: 321. Kandydatów na próbie odkrywczej: 4 (z samego przypadku spodziewane ok. 8). Potwierdzonych na próbie niewidzianej: 1 (z samego przypadku spodziewane ok. 0.2).

### Kandydaci i ich wynik na próbie potwierdzającej

| Int. | Strategia | Zakres | Cecha = wartość | Odkr.: n | Odkr.: śr. R | Odkr.: t | Potw.: n | Potw.: śr. R | Potw.: t | Wynik |
|---|---|---|---|---|---|---|---|---|---|---|
| 1d | donchian_breakout | stocks | vol = niska | 531 | +0.205 | 2.5 | 497 | +0.186 | 2.0 | POTWIERDZONY |
| 4h | donchian_breakout | crypto | d1_trend = zgodny | 488 | +0.154 | 2.1 | 49 | +0.284 | 1.2 | za mała próba |
| 4h | donchian_breakout | crypto | vol = niska | 264 | +0.267 | 2.6 | 24 | -0.513 | -1.8 | za mała próba |
| 4h | donchian_breakout | wszystkie | vol = niska | 370 | +0.185 | 2.2 | 219 | -0.204 | -2.0 | nie utrzymał się |
