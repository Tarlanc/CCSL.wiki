# Baustein: Grundlagen - Methoden - Auswertung Web-spezifischer Daten
Quick Links: [Home](Home) | [Konzept Grundlagenveranstaltung](Konzept-Grundlagenveranstaltung) | [Bausteine](Bausteine)

## Bezeichnung: 
Auswertung Web-spezifischer Daten

## Veranstaltung: 
CCS-Grundlagen
 
## Teilbereich: 
Methoden

## Bearbeitet von: 
Mario Haim

## Empfohlenes Studienniveau: 
MA

## Lernziele: 
* Grundverständnis der statistischen Problematik nicht-normaler Verteilungen
* Kenntnis einiger nicht-normaler Verteilungen (Poisson, Binomial und Neg.-Bin., Exponentiell)
* Grundverständnis für statistischen Umgang mit Sequenz-/Zeitreihen-/Mehrebenendaten

## Voraussetzungen: 
Statistik & Datenauswertung (min. Grundkurs, besser Vertiefungskurs)

## Querverweise: 
* [Datentypen und Datenstrukturen](Baustein-GL-Einf-Daten)
* [Automatische Sammlung von Daten über die Welt](Baustein-GL-Anw-Welt)
* [Anwendung: Ausgefallene Verfahren](Baustein-GL-Prog-Weitere)

## Inhalt: 
* Nicht-normal-verteilte Daten
* Exponentialverteilung
* Binomial und negativ-binomiale Verteilung
* Poisson-Verteilung
* Logistische Regression
* Abläufe als Daten
* Bedingte Sequenzen
* Zeitreihen
* Verschachtelte Daten
* Mehrebenen
* "big data"
* Herausforderungen allzu großer Datenmengen
* Sinnhaftigkeit von Irrtumswahrscheinlichkeiten bei großem N
 
## Didaktik: 
Der Baustein kommt inhaltlich ein wenig wie eine Resterampe daher. Die Stringenz muss daher in erster Linie aus dem Narrativ erwachsen. Hier bietet sich das verbindende CSS-Thema an, wie es überhaupt zum Bedarf nach diesen "Resten" kommt -- "neue" Datenarten. Insbesondere das Internet und dabei dann insbes. Tracking-Daten fordern uns als Fach, angemessene Auswertungsverfahren zu nutzen, da sich die Daten in ihrer Genese nicht mit herkömmlichen Befragungs-, Beobachtungs- oder Inhaltsanalyse-Daten, egal ob experimentell oder nicht, auswerten lassen.

Das liegt einerseits an der Verteilung: Die Grundannahme normal verteilter Daten passt im Netz nicht immer (vgl. Aufmerksamkeitsökonomie, algorithmisch kuratierte Medienumgebungen etc.), stattdessen sind Daten verzerrt, etwa zugunsten vieler Datenpunkte an einem Ende der Skala. In solchen Fällen hilft die herkömmliche Regression (oder ähnliche Verfahren) nicht; stattdessen behelfen wir uns beispielsweise mit logistischer Regression und Poisson- oder Neg.-Bin.-Verteilung.

Das liegt andererseits am Informationsgehalt: Daten aus dem Netz entsprechen nicht immer einzelnen Personen oder Beiträgen, wie wir das gewohnt sind. Stattdessen haben wir es mit Abläufen zu tun (es passieren mehrere Dinge hintereinander, etwa bei Klickpfaden oder bei Zeitreihen). Hier jeweils auf das Grundverständnis eingehen, wie diese Daten handhabbar gemacht werden können (Analyseeinheit, Struktur eines Datensatzes) und wie sie für (meist bekannte) Verfahren der Auswertung aufbereitet werden können (z.B. für Regressionen, Monte-Carlo-Simulationen, etc.). Alternativ haben wir es im Web auch immer wieder mit Mehrebenendaten zu tun, die etwas komplexer in der Auswertung (weil eigenes Verfahren) sind, aber sich mit Regressionsgrundverständnis zumindest gut erklären lassen.

## Zeitbedarf: 
45 min

## Lehrmaterialien: 
* https://seeing-theory.brown.edu/ 


## Mögliche Übungen: 
* Lesen (& Vorstellen) einer entsprechenden Studie
* Fragen zu Verteilungen und/oder Begriffen
* Vorhandenen Datensatz beschreiben und Anknüpfungspunkte für Auswertungen diskutieren

## Mögliche Prüfungsleistung:
_siehe Übungen_

## Literatur: 
* 