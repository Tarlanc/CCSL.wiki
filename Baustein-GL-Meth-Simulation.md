# Baustein: Grundlagen - Methoden - Simulationen
Quick Links: [Home](Home) | [Konzept Grundlagenveranstaltung](Konzept-Grundlagenveranstaltung) | [Bausteine](Bausteine)

## Bezeichnung: 
Simulationen

## Veranstaltung: 
CCS-Grundlangen

## Teilbereich: 
Methoden

## Bearbeitet von: 
Mario Haim

## Empfohlenes Studienniveau: 
BA (falls nur kurzer Überblick mit Beispielen), MA (mit Umsetzung, Entwicklungen und Limitationen)

## Lernziele: 
* Verständnis für Anwendungsfälle entwickeln
* Grundbegriffe kennen
* Monte-Carlo/Bootstrapping einmal selbst durchführen
* Einordnung nicht selbst durchgeführter Simulationen, Lektürekompetenz

## Voraussetzungen: 
Statistik-Grundkenntnisse (insbes. Gesetz der großen Zahlen, Stichprobenfehler, Standardfehler, Wahrscheinlichkeitsverteilungen); idealerweise statistisches Wissen um Beispiel (siehe Didaktik)

## Querverweise: 
* [Datentypen und Datenstrukturen](Baustein-GL-Einf-Daten)
* [Generelle rechtliche, technische und ethische Überlegungen](Baustein-GL-Einf-Ueberlegungen)

Umsetzung:
* [Anwendung: Monte Carlo Simulation](Baustein-GL-Prog-MC)
* [Anwendung: Agentenbasierte Modelle](Baustein-GL-Prog-ABM)

## Inhalt: 
* Monte-Carlo-Simulation
  * Definition und Anwendungsfälle
  * Zufallszahlen und Gesetz der großen Zahlen
  * Interpretation und Limitationen
* Bootstrapping
  * Definition und Anwendungsfälle
  * Stichprobenziehung und Zufallsstichproben
  * Interpretation und Limitationen
* Agentenbasierte Modellierung ("agent-based modeling")
  * Definition und Anwendungsfälle
  * Agenten, Umwelt und Regeln
  * Interpretation und Limitationen
 
## Didaktik: 
* Der Baustein lebt von Beispielen. Diese lassen sich in kleinen Portionen auch selbst ausprobieren (Stichwort: konstruktives Lernen). Es gibt zudem zu allen drei zentralen Inhalten (Monte-Carlo, Bootstrapping, ABM) gute Visualisierungen online. Es bietet sich also an, ein "bekanntes" Beispiel einzuführen (zB fiktiver t-Test zur Handynutzung in Minuten täglich zwischen KW-Studis und Sport-Studis → https://www.generatedata.com/); anschließend Monte-Carlo-Einführung (zB per Video-Beispiel) und selbes Beispiel simuliert; anschließend Bootstrapping-Einführung (zB via Online-Visualisierung) und Standardfehler bootstrappen; schließlich ABM-Einführung und Frage bei bestimmter Anzahl an Kennenlernmöglichkeiten zwischen KW- und Sport-Studis, wie weit sich die Nutzungsdauer in Beziehungen angleichen könnte


## Zeitbedarf: 
90 min

## Lehrmaterialien: 
* https://seeing-theory.brown.edu/ (insbes. zu Central Limit Theorem und zu Bootstrapping)
* https://www.youtube.com/watch?v=7ESK5SaP-bc

## Mögliche Übungen: 
* Lesen (& Vorstellen) einer entsprechenden Studie
* Fragen zu Begriffen
* Pseudo-Skript-Erstellung, wie etwa Monte Carlo für ein vergleichbares Beispiel aussehen könnte (Pseudo meint hier: in menschlicher Sprache algorithmische Anweisungen formulieren, also wie Programmierung, nur ohne tatsächliche Programmiersprache)
* Design eigener ABM Studie (Methodenteil schreiben)


## Mögliche Prüfungsleistung:
_siehe Übungen_ 

## Literatur: 
* Bankes, S., Lempert, R., & Popper, S. (2002). Making Computational Social Science Effective: Epistemology, Methodology, and Technology. Social Science Computer Review, 20(4), 377–388. https://doi.org/10.1177/089443902237317
* Doran, J., & Gilbert, N. (1995). Simulating Societies: An Introduction. In N. Gilbert & J. Doran (Eds.), Simulating societies: The computer simulation of social phenomena (2nd ed., pp. 1–18). London: UCL Press.
* Rand, W., & Rust, R. T. (2016). The simple rules of a complex world: William Rand and Roland Rust. European Journal of Marketing, 50(3/4), 658–660. https://doi.org/10.1108/EJM-02-2016-0109
* Waldherr, A., & Wettstein, M. (2019). Bridging the Gaps: Using Agent-Based Modeling to Reconcile Data and Theory in Computational Communication Science. International Journal of Communication, 13, 3976–3999.