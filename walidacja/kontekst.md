### Punkt odniesienia (wszystkie sygnaly, bez filtra)

| Interwał | Strategia | Odkrywcza: n | Odkrywcza: śr. R | Potwierdzająca: n | Potwierdzająca: śr. R | Granica prób |
|---|---|---|---|---|---|---|
| 1d | donchian_breakout | 3979 | -0.031 | 2453 | -0.069 | 2017-04-19 |
| 1d | mean_reversion | 1741 | -0.149 | 1515 | -0.119 | 2017-04-19 |
| 1d | trend_pullback | 2774 | -0.021 | 1701 | -0.067 | 2017-04-19 |
| 1h | donchian_breakout | 5591 | -0.103 | 3261 | -0.196 | 2026-01-02 |
| 1h | mean_reversion | 2425 | -0.186 | 1867 | -0.110 | 2026-01-02 |
| 1h | trend_pullback | 3177 | -0.172 | 2352 | -0.114 | 2026-01-02 |
| 4h | donchian_breakout | 1339 | -0.009 | 721 | -0.163 | 2026-03-23 |
| 4h | mean_reversion | 564 | -0.223 | 473 | -0.114 | 2026-03-23 |
| 4h | trend_pullback | 747 | +0.007 | 573 | -0.231 | 2026-03-23 |

Filtrów z wystarczającą próbą: 322. Kandydatów na próbie odkrywczej: 5 (z samego przypadku spodziewane ok. 8). Potwierdzonych na próbie niewidzianej: 1 (z samego przypadku spodziewane ok. 0.2).

### Kandydaci i ich wynik na próbie potwierdzającej

| Int. | Strategia | Zakres | Cecha = wartość | Odkr.: n | Odkr.: śr. R | Odkr.: t | Potw.: n | Potw.: śr. R | Potw.: t | Wynik |
|---|---|---|---|---|---|---|---|---|---|---|
| 1d | donchian_breakout | stocks | vol = niska | 531 | +0.205 | 2.5 | 500 | +0.182 | 2.0 | POTWIERDZONY |
| 4h | donchian_breakout | crypto | d1_trend = zgodny | 490 | +0.149 | 2.0 | 47 | +0.343 | 1.4 | za mała próba |
| 4h | donchian_breakout | crypto | vol = niska | 266 | +0.256 | 2.5 | 22 | -0.459 | -1.5 | za mała próba |
| 4h | donchian_breakout | wszystkie | vol = niska | 372 | +0.178 | 2.1 | 221 | -0.212 | -2.1 | nie utrzymał się |
| 4h | trend_pullback | wszystkie | session = usa | 271 | +0.162 | 2.0 | 240 | -0.264 | -3.3 | nie utrzymał się |
