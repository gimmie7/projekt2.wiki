## 1. Messungen
Datum: 17.04.2018
### Was wurde gemessen
Bei folgenden Verbrauchern wurde während 30-40 Sekunden jede Sekunde die Wirk-, Blind- und Scheinleistung gemessen.
* Lampe mit 6W
* Bügeleisen mit 1930-2300W
* Wasserkocher mit 2000W und 0.75L Inhalt
* Wasserkocher mit 2000W und 1.5L Inhalt

### Erkenntnisse
Beim Bügeleisen und dem Wasserkocher ist die Blind- und Scheinleistung jeweils gleich und bei der Lampe fast gleich. Dies kann aus unserer Sicht nicht sein und ist wahrscheinlich ein Messfehler. Die Wirkleistung scheint einigermassen realistisch zu sein, wenn auch deutlich tiefer als jeweils auf dem Gerät vermerkt ist, nämlich ungefähr die Hälfte davon.

Momentan werden folgende Register aus dem EM340 ausgelesen: Wirkleistung P = 292 (0124h), Scheinleistung S = 294 (0126h), Blindleistung Q = 296 (0128h).

Korrektur: es wurden die falschen Register ausgelesen, d.h. 290 anstatt 292, 292 anstatt 294 usw. Sobald das korrigiert wurde, kamen realistische Werte. Bspw. für das Bügeleisen eine Wirk- und Scheinleistung von 2023 W bzw. VA und keine Blindleistung.