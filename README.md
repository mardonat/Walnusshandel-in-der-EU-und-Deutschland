## Walnuss-Handel in Deutschland

Dieses Notebook untersucht den Außenhandel mit Walnüssen anhand von
Eurostat-Comext-Daten. Es lädt Handelsdaten zu Walnüssen mit und ohne Schale
herunter, berechnet Handelsmengen und Einheitswerte und erstellt mehrere
Grafiken für die EU und Deutschland.

Die Auswertung ist explorativ. Sie beschreibt gemeldete Handelsdaten und
ersetzt keine vollständige Versorgungsbilanz.

## Kontext
Pro Person wurde im Jahr 2025 in Deutschland rund 5.8 kg Schalenobst konsumiert [5]. Davon machen rund 22% Erdnüsse, 18% Mandeln, 13% Haselnüsse, 11% Cashews, 10% Walnüsse, 9% Pistazien und 17 % Sonstiges aus [1].
Für Deutschland werden für 2024/25 ein jährlicher Konsum von rund 560 Gramm Walnüsse pro Person genannt [2].
Für Deutschland enden die genannten detaillierten Produktionsangaben zu Walnüssen nach dem Jahr 2002. Für das Jahr 2000 wurden 11'000 Walnussbäume gemeldet mit einer Produktion von insgesamt 200t, mit einem mittleren Ertrag von 27.2 kg/Baum [6]. Die Erträge schwankten zwischen den Jahren mit 17.5, 11.7, 21.2, 21.9 kg/Baum für die Jahre 1996 - 1999.
Seit dem Jahr 2017 wird die Walnuss wieder expliziet bei der alle 5 Jahre durchgeführten Baumobstanbauerhebung abgefragt. Im Jahr 2017 bewirtschafteten deutschlandweit 497 Betriebe 291 ha Walnussbaumanlagen [7]. Im Jahr 2022 stieg der Anteil auf 533 Betriebe und 734 ha [8].
Die Zahl der Nussanbaubetriebe (alle Arten von Nüssen) stieg von etwa 500 im Jahr 2015 auf 830 im Jahr 2024, während die Anbaufläche von rund 700 auf 1.600 Hektar zunahm [2]. Der Öko-Walnussanbau in Deutschland im Jahr 2022 wurde auf 372 ha durchgeführt [3]. In der EU27 wurde die Walnusanbaufläche von 2015 bis 2024 um 5k ha erweitert (enstrpicht 5.1%) [4]. Das BMEL dokumentiert die Versorgungsbilanzen nur gesammelt für Schalenobst (Summe aller Walnüsse, Haselnüsse, Mandeln, Paranüsse, Cashewnüsse, Pistazien, Esskastanien, Erdnüsse (nicht zur Ölgewinnung), Kokosnüsse und andere Schalenfrüchte inkl. Mischungen). Für die Saison 2024/2025 lag die Einfuhr von Schalenobst bei 710 kt, Ausfuhr bei 218 kt, Inlandsverwendung 492 kt, Marktverluste bei 10 kt und der Verbrauch bei 482 kt [5].


<img src="https://github.com/mardonat/Walnusshandel-in-der-EU-und-Deutschland/blob/main/images/Walnussflaechen_22_17_aenderung.png" width="700" />
Fig.1: Walnussanbaufläche und Anzahl der Betriebe je Bundesland. In Klammern steht die Veränderung der Fläche [%] im Vergleich zum Jahr 2017.


## Datengrundlagen
[1] AMI, 2026_11_26_AMI_OG-3073 (abgerufen am 09.12.2026)

[2] Nussbilanz BLE (abgerufen am 09.12.2026)(https://www.ble.de/SharedDocs/Pressemitteilungen/DE/2025/251212_Nuesse.html)

[3] AMI, 2022_10_20_AMI_OL-I-453 (abgerufen am 09.12.2026)

[4] AMI, (AMI, 206_06_18_AMI_OG-3027) (abgerufen am 09.12.2026)

[5] BMLE - Versorgunsbilanzen 2025 - Tabelle 4041100 (https://www.bmel-statistik.de/fileadmin/daten/4041100-0000.xlsx)

[6] Anbau, Ertrag und Ernte von Obst; STATISTISCHES JAHRBUCH UBER ERNÄHRUNG LANDWIRTSCHAFT UND FORSTEN 2002 - Tabelle 119 (S.156).

[7] Land- und Forstwirtschaft, Fischerei Landwirtschaftliche Bodennutzung - Baumobstflächen - Fachserie 3 Reihe 3.1.4 -  Statistisches Bundesamt (Destatis), 2017

[8] Land- und Forstwirtschaft, Fischerei Landwirtschaftliche Bodennutzung - Baumobstflächen - Fachserie 3 Reihe 3.1.4 -Statistisches Bundesamt (Destatis), 2022


## Datenquelle und Abgrenzung

Die Handelsdaten stammen aus Eurostat Comext, Datensatz `DS-045409`:

- [Eurostat Comext API – DS-045409](https://ec.europa.eu/eurostat/api/comext/dissemination/sdmx/2.1/data/DS-045409)

Das Notebook fragt Daten für den Zeitraum 2010 bis 2026 ab. Die Daten des
laufenden Jahres können unvollständig sein; der tatsächlich verfügbare
Datenstand hängt vom Abrufzeitpunkt ab.

Verwendete Produktcodes:

- `08023100`: Walnüsse in der Schale
- `08023200`: Walnüsse ohne Schale

Die beiden Produktformen werden in den Zeitreihen getrennt betrachtet.
Ihre Gewichte sollten nicht ohne Weiteres zu einer Gesamtmenge addiert
werden, da die Schale einen Teil des Gewichts ausmacht.


## Kennzahlen und wichtige Einschränkungen

 

Der als Preis dargestellte Wert wird aus Handelswert und Handelsmenge
berechnet:

$$
\text{Importpreis in €/kg} = \frac{\text{Handelswert in €}}{\text{Handelsmenge in kg}}
$$

Der Importpreis ist ein **Handelseinheitswert** und kein beobachteter
Markt- oder Verkaufspreis. Er kann unter anderem durch Unterschiede bei
Qualität, Sorte, Lieferbedingungen und Zusammensetzung der gehandelten Ware
beeinflusst sein.

<img src="https://github.com/mardonat/Walnusshandel-in-der-EU-und-Deutschland/blob/main/images/eu_walnuss_importpreise.png" width="700" />

Fig.2: Preisentwicklung für Walnüsse mit und ohne Schale seit dem Jahr 2010 für importierte Ware.

Die importierte Menge nach Deutschland hat sich im Verlauf der Zeit erhöht. Die Erhöhung ist vor allem bei Ware ohne Schale zu beobachten, wo sich der jährlicher Improt verfünffacht hat. Der Import von Ware mit Schale blieb annähernd konstant.
Dieses Muster ist auf EU-Ebene nicht zu beobachten.

<img src="https://github.com/mardonat/Walnusshandel-in-der-EU-und-Deutschland/blob/main/images/walnuss_extra_eu_importe_deutschland_eu.png" width="700" />

Fig.3: Importierte Ware nach Deutschland und EU im Verlauf der Zeit für Walnüsse mit Schale und ohne Schale.


Die importierten Waren kommen aus verschiedenen Ländern in unterschiedlichen Mengen. Zudem unterscheiden sich die Länder im Anteil an exportierter Ware mit Schale und ohne Schale. Deutschland exportiert zudem Ware in andere Länder, wobei es sich vorallem um Ware ohne Schale handelt. Das Diagramm (Fig.3) gibt Auskunft über den Warenstrom nach und aus Deutschland für das Kalenderjahr 2025.

<img src="https://github.com/mardonat/Walnusshandel-in-der-EU-und-Deutschland/blob/main/images/shankey_2025_germany.png" width="700" />

Fig.4: Sankey Diagramm der importierten und exportierten Waren Walnüsse mit Schale und ohne Schale für das Kalenderjahr 2025.





