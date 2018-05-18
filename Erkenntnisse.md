## 1. Messungen
Datum: 17.04.2018
### Was wurde gemessen
Bei folgenden Verbrauchern wurde während 30-40 Sekunden jede Sekunde die Wirk-, Blind- und Scheinleistung gemessen.
* Lampe mit 6W Nennleistung
* Bügeleisen mit 1930-2300W Nennleistung
* Wasserkocher mit 2000W Nennleistung und 0.75L Inhalt 
* Wasserkocher mit 2000W Nennleistung und 1.5L Inhalt

### Erkenntnisse
Beim Bügeleisen und dem Wasserkocher ist die Blind- und Scheinleistung jeweils gleich und bei der Lampe fast gleich. Dies kann aus unserer Sicht nicht sein und ist wahrscheinlich ein Messfehler. Die Wirkleistung scheint einigermassen realistisch zu sein, wenn auch deutlich tiefer als jeweils auf dem Gerät vermerkt ist, nämlich ungefähr die Hälfte davon.

Momentan werden folgende Register aus dem EM340 ausgelesen: Wirkleistung P = 292 (0124h), Scheinleistung S = 294 (0126h), Blindleistung Q = 296 (0128h).


Korrektur: es wurden die falschen Register ausgelesen, d.h. 290 anstatt 292, 292 anstatt 294 usw. Sobald das korrigiert wurde, kamen realistische Werte. Bspw. für das Bügeleisen eine Wirk- und Scheinleistung von 2023 W bzw. VA und keine Blindleistung.

## 2. Messungen
Datum: 11.05.2018
### Was wurde gemessen
Bei folgenden Verbrauchern wurde während 30-40 Sekunden jede Sekunde die Wirk-, Blind- und Scheinleistung gemessen sowie zusätzlich noch Spannung (in Volt) und Stromverbrauch (in Ampère).
* Bügeleisen mit 1930-2300W Nennleistung
* Wasserkocher mit 2000W Nennleistung und 1L Inhalt
* Toaster mit 800W Nennleistung
* Stabmixer mit 220W Nennleistung
* Heizlüfter
* Haarfön
* Samsung TV
* Nespresso-Maschine

### Erkenntnisse
Geräte wie TV, Laptop und Kaffeemaschine weisen extrem hohe Schwankungen bezüglich Wirk-, Schein- und Blindleistung auf. Dies wird bestimmt eine Herausforderung, solche Geräte automatisch zu erkennen. 

Die anderen Geräte haben einen recht kontinuierlichen Leistungsverbrauch. Was jedoch eine Herausforderung darstellen könnte sind Geräte wie bspw. das Bügeleisen, welches bis zu einer bestimmten Temperatur aufheizt (und somit Wirk- und Scheinleistung aufweist) und dann automatisch für einige Sekunden ausschaltet (keine Wirk- und Scheinleistung mehr). Nach einiger Zeit schaltet es dann wieder ein usw.

Geräte mit einem kontinuerlichen Leistungsverbrauch können wahrscheinlich schon allein durch Kombinatorik recht gut erkannt werden. Dazu erfassen wir für einen ersten Versuch zu jedem Gerät den Median für Wirk-, Schein- und Blindleistung sowie Stromverbrauch. Danach werden alle möglichen Kombinationen daraus berechnet und diejenige gewählt, die am nächsten bei den aktuell gemessenen Zählerdaten liegt. Dadurch kann festgestellt werden, welche Geräte momentan gerade am laufen sind. Allerdings werden wir mit Kombinatorik allein wohl bald in ein Performance- oder Memoryproblem laufen. Mit 3 gibt es schon 7 Kombinationen, mit 4 Geräten schon 15 usw.

## Kombinatorik
Aus den erfassten Zählerdaten haben wir für jedes Gerät eine Signatur erstellt (Samsung TV und Nespresso Maschine ausgeschlossen). Dazu haben wir von der Wirk-, Schein- und Blindleistung sowie Stromverbrauch jeweils den Median genommen, um allfällige Ausreisser zu eliminieren.

Das Ziel ist es, zu einem bestimmten Zeitpunkt feststellen zu können, welche Geräte gerade aktiv sind. Dazu wird der aktuell vom EM340 gemessene Totalverbrauch mit allen möglichen Kombinationen der Signaturen verglichen:

Differenz = |P_Total - P_Kombination| + |S_Total - S_Kombination| + |Q_Total - Q_Kombination| + |I_Total - I_Kombination|

Die Gerätekombination, deren Differenz am nächsten bei 0 liegt, wird ausgewählt.

### Ergebnisse
Einzelne Geräte wurden alle erkannt => 100% Trefferquote.
Kombinationen aus 2-3 Geräten wurden mehrheitlich auch erkannt.

Genauere Ergebnisse folgen...

### Erkenntnisse
Die nicht erkannten Kombinationen führen wir darauf zurück, dass der einzeln gemessene Verbrauch eines Gerätes nicht zwingend gleich sein muss wie der Verbrauch, den das Gerät in Kombination mit anderen Geräten aufweist.
Weiter fallen nicht alle Parameter gleich fest ins Gewicht. Der Stromverbrauch mit 2A verglichen mit der Wirkleistung von 1000W fällt somit praktisch nicht mehr ins Gewicht, obwohl er vielleicht gerade entscheidend sein könnte.