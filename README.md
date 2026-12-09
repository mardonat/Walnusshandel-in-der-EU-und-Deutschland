# Walnuss-Handel in der EU und Deutschland

Dieses Notebook untersucht den Außenhandel mit Walnüssen anhand von
Eurostat-Comext-Daten. Es lädt Handelsdaten zu Walnüssen in und ohne Schale
herunter, berechnet Handelsmengen und Einheitswerte und erstellt mehrere
Grafiken für die EU und Deutschland.

Die Auswertung ist explorativ. Sie beschreibt gemeldete Handelsdaten und
ersetzt keine vollständige Versorgungsbilanz.

## Kontext
Pro Jahr werden in Deutschland rund 5.8 kg Schalenobst konsumiert. Davon machen rund 22% Erdnüsse, 18% Mandeln, 13% Haselnüsse, 11% Cashews, 10% Walnüsse, 9% Pistazien und 17 Sonstiges aus [1].
Für Deutschland werden für 2024/25 ein jährlicher Konsum von rund 560 Gramm Walnüsse pro Person genannt [2].
Die Zahl der Nussanbaubetriebe stieg von etwa 500 im Jahr 2015 auf 830 im Jahr 2024, während die Anbaufläche von rund 700 auf 1.600 Hektar zunahm [2]. Der Öko-Walnussanbau in Deutschland im Jahr 2022 wurde auf 372 ha durchgeführt [3]. In der EU27 wurde die Walnusanbaufläche von 2015 bis 2024 um 5k ha erweitert (enstrpicht 5.1%) [4]. Das BMEL dokumentiert die Versorgungsbilanzen nur gesammelt für Schalenobst (Summe aller Walnüsse, Haselnüsse, Mandeln, Paranüsse, Cashewnüsse, Pistazien, Esskastanien, Erdnüsse (nicht zur Ölgewinnung), Kokosnüsse und andere Schalenfrüchte inkl. Mischungen). Für die Saison 2024/2025 lag die Einfuhr von Schalenobst bei 710 kt, Ausfuhr bei 218 kt, Inlandsverwendung 492 kt, Marktverluste bei 10 kt und der Verbrauch bei 482 kt [5].
Für Deutschland enden die genannten detaillierten Produktionsangaben zu Walnüssen nach dem Jahr 2002. Im Jahr 2000 wurden 11'000 Walnussbäume gemeldet mit einer Produktion von 200t, mit einem mittleren Ertrag von 27.2 kg/Baum. Die Erträge schwankten zwischen den Jahren mit 17.5, 11.7, 21.2, 21.9 kg/Baum für die Jahre 1996 - 1999 [3].

# Datengrundlagen
[1] AMI, 2026_11_26_AMI_OG-3073 (abgerufen am 09.12.2026)

[2] Nussbilanz BLE (abgerufen am 09.12.2026)(https://www.ble.de/SharedDocs/Pressemitteilungen/DE/2025/251212_Nuesse.html)

[3] AMI, 2022_10_20_AMI_OL-I-453 (abgerufen am 09.12.2026)

[4] AMI, (AMI, 206_06_18_AMI_OG-3027) (abgerufen am 09.12.2026)

[5] BMLE - Versorgunsbilanzen 2025 - Tabelle 4041100 (https://www.bmel-statistik.de/ernaehrung/versorgungsbilanzen/obst-gemuese-zitrusfruechte-schalen-und-trockenobst)



## Fragestellungen

- Wie entwickeln sich die Extra-EU-Importeinheitswerte für Walnüsse?
- Wie verändern sich die deutschen Import- und Exportmengen sowie
  Einheitswerte?
- Welche Partnerländer erscheinen in der deutschen Handelsauswertung?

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

## Was das Notebook erstellt

Das Notebook erzeugt:

- eine Zeitreihe der Extra-EU-Importeinheitswerte in die EU;
- eine Übersicht deutscher Import- und Exportmengen und -einheitswerte;
- eine interaktive Sankey-Grafik zum deutschen Handel für 2025.

Die heruntergeladenen Daten und die Grafiken werden beim Ausführen lokal
gespeichert. 

## Kennzahlen und wichtige Einschränkungen

### Handelsmenge

Der verwendete Eurostat-Indikator `QUANTITY_IN_100KG` gibt die Menge in
100-Kilogramm-Einheiten an. Das Notebook rechnet diesen Wert für
Kilogramm mit 100 und für Tonnen mit 10 um.

### Einheitswert

Der als Preis dargestellte Wert wird aus Handelswert und Handelsmenge
berechnet:

$$
\text{Einheitswert in €/kg} = \frac{\text{Handelswert in €}}{\text{Handelsmenge in kg}}
$$

Dieser Wert ist ein **Handelseinheitswert**, kein zwingend beobachteter
Markt- oder Verkaufspreis. Er kann unter anderem durch Unterschiede bei
Qualität, Sorte, Lieferbedingungen und Zusammensetzung der gehandelten Ware
beeinflusst sein.

### Deutschland-Grafik

Die Deutschland-Auswertung verwendet Deutschland als Meldeland und
unterscheidet Importe und Exporte. Die Auswahl und Summierung der
Handelspartner beeinflusst die Ergebnisse. Eurostat kann neben einzelnen
Ländern auch Partneraggregate ausweisen; diese sollten nicht gleichzeitig
mit den dazugehörigen Länderwerten gezählt werden.

### Sankey-Grafik

Die Sankey-Grafik fasst Importe in einem gemeinsamen Pool zusammen und zeigt
anschließend Exporte sowie einen rechnerischen Rest. **Importe minus Exporte
sind kein direkt gemessener Verbrauch oder Eigenkonsum.** Für eine
Verbrauchsbilanz wären weitere Größen, zum Beispiel inländische Erzeugung
und Lagerveränderungen, zu berücksichtigen.

Die Darstellung zeigt außerdem keine nachgewiesene physische Weiterleitung
derselben Ware von bestimmten Importpartnern zu bestimmten Exportzielen.
Sie ist eine vereinfachte Visualisierung von Handelsdaten.

## Literatur- und Versorgungskontext

Die folgenden Quellen dienen als ergänzender Kontext. Ihre Angaben können
sich auf andere Zeiträume oder größere Warengruppen als Walnüsse beziehen
und sind nicht automatisch Teil der Eurostat-Auswertung.

- [BLE: Pressemitteilung zu Nüssen](https://www.ble.de/SharedDocs/Pressemitteilungen/DE/2025/251212_Nuesse.html)
- [BMEL: Versorgungsbilanzen für Obst, Gemüse, Schalen- und Trockenobst](https://www.bmel-statistik.de/ernaehrung/versorgungsbilanzen/obst-gemuese-zitrusfruechte-schalen-und-trockenobst)
- [Fruchthandel: Bericht zu kalifornischen Walnüssen](https://www.fruchthandel.de/news/kalifornien-starke-walnussernte-202526-wachsende-nachfrage-deutschland-und-eu)
- [Wikifarmer: Walnut imports and prices](https://wikifarmer.com/library/en/article/walnut-imports-prices-2026)

AMI-Material, das bei der Recherche verwendet wurde, ist nicht als Datei
beigefügt. Bitte Nutzungs- und Weitergabebedingungen prüfen, bevor daraus
übernommene Tabellen, Grafiken oder umfangreiche Daten veröffentlicht
werden.



## Nutzung und Rechte

Dieses Repository enthält das Notebook, nicht die heruntergeladenen
Rohdaten. Die Weitergabe von Daten, Berichten oder Materialien Dritter kann
eigenen Nutzungsbedingungen unterliegen. Eine Lizenz für das Notebook würde
nicht automatisch Rechte an diesen Drittmaterialien einschließen.
