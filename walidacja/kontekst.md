### Punkt odniesienia (wszystkie sygnaly, bez filtra)

| Interwał | Strategia | Odkrywcza: n | Odkrywcza: śr. R | Potwierdzająca: n | Potwierdzająca: śr. R | Granica prób |
|---|---|---|---|---|---|---|
| 1d | donchian_breakout | 3979 | -0.031 | 2453 | -0.069 | 2017-04-19 |
| 1d | mean_reversion | 1741 | -0.149 | 1515 | -0.119 | 2017-04-19 |
| 1d | trend_pullback | 2774 | -0.021 | 1701 | -0.067 | 2017-04-19 |
| 1h | donchian_breakout | 5622 | -0.100 | 3273 | -0.200 | 2026-01-05 |
| 1h | mean_reversion | 2447 | -0.193 | 1859 | -0.098 | 2026-01-05 |
| 1h | trend_pullback | 3183 | -0.173 | 2369 | -0.115 | 2026-01-05 |
| 4h | donchian_breakout | 1345 | -0.013 | 723 | -0.156 | 2026-03-26 |
| 4h | mean_reversion | 566 | -0.222 | 482 | -0.125 | 2026-03-26 |
| 4h | trend_pullback | 758 | +0.014 | 575 | -0.248 | 2026-03-26 |

Filtrów z wystarczającą próbą: 323. Kandydatów na próbie odkrywczej: 5 (z samego przypadku spodziewane ok. 8). Potwierdzonych na próbie niewidzianej: 1 (z samego przypadku spodziewane ok. 0.2).

### Kandydaci i ich wynik na próbie potwierdzającej

| Int. | Strategia | Zakres | Cecha = wartość | Odkr.: n | Odkr.: śr. R | Odkr.: t | Potw.: n | Potw.: śr. R | Potw.: t | Wynik |
|---|---|---|---|---|---|---|---|---|---|---|
| 1d | donchian_breakout | stocks | vol = niska | 531 | +0.205 | 2.5 | 500 | +0.182 | 2.0 | POTWIERDZONY |
| 4h | donchian_breakout | crypto | d1_trend = zgodny | 490 | +0.149 | 2.0 | 53 | +0.299 | 1.3 | za mała próba |
| 4h | donchian_breakout | crypto | vol = niska | 266 | +0.256 | 2.5 | 23 | -0.451 | -1.5 | za mała próba |
| 4h | donchian_breakout | wszystkie | vol = niska | 374 | +0.171 | 2.0 | 220 | -0.205 | -2.0 | nie utrzymał się |
| 4h | trend_pullback | wszystkie | session = usa | 275 | +0.168 | 2.1 | 245 | -0.273 | -3.5 | nie utrzymał się |
