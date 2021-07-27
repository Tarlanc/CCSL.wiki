Quick Links: [Home](Home) | [Bausteine](Bausteine)

_Bearbeitet von: Domahidi, Emese; Boczek, Karin; Possler, Daniel; Schindler, Max; Stoll, Anke; Hase, Valerie_

# Anforderungen
## Generelle Überlegung: 
Der vorgeschlagene Basiskurs “Automatische Inhaltsanalyse” (automatische IA) beinhaltet einen modularen Aufbau mit theoretischen und praktischen Elementen. Empfohlen wird ein modularer Aufbau, weil Dozierende aus mehreren Lernzielen je nach ihren Präferenzen, ihrer Expertise und dem Fachwissen ihrer Studierenden wählen können. Der Kurs bietet einen grundsätzlichen Einblick in die automatisierte Inhaltsanalyse und die wichtigsten Schritte der Methode, geht dann aber spezifischer auf eine Methode (Diktionäre oder Supervised Machine Learning) ein. Die Studierenden können diese Methode nach Abschluss des Seminars selbstständig anwenden und beispielsweise eine eigene empirische Analyse durchführen.
Alternativ ist auch ein Kurs basierend nur auf theoretischen Elementen möglich, indem keine empirische Arbeit unterrichtet wird (z.B. als Vorlesung). Der Kurs bietet dann einen sehr breiten theoretischen, methodischen und empirischen Einblick in die automatische IA. Studierende haben nach Abschluss des Kurses von den wichtigsten Methoden einmal gehört und kennen sehr grob das Vorgehen bei der Codierung, sind aber keine Expert:innen darin, eine der Methoden selbst anzuwenden. In dem Fall sind die Lernziele (Praxis) und Inhalte (Praxis) verzichtbar. Selbstverständlich ist auch eine Kombination beider Ansätze möglich, beispielsweise eine Vorlesung zu den theoretischen Inhalten mit anschließender Vertiefung der praktischen Umsetzung in einer Übung.
Der Basiskurs automatische Inhaltsanalyse ist als Folge-/Aufbaukurs nach dem Besuch einer allgemeinen Einführung in Computationale Methoden angedacht. Erwartet werden erste Kenntnisse über die Methoden und Relevanz von Computational Communication Science (z.B. typische “Big Data” Datensätze etwa: CSV-Files mit Tweets; Ordner mit .txt-Files, .json). Gleichzeitig verfügen Studierende bereits über Grundlagen in empirischer Forschung, Statistik und speziell der manuellen Inhaltsanalyse. Studierende kennen auch basale Struktur und Funktionen einer Programmiersprache wie R oder Python (z. B. Objekte, Funktionen, Manipulation von Daten, basales Vorgehen für “Troubleshooting” beim Programmieren). 
# Lernziele und Inhalte
## Lernziel 1: Erkenntnistheorie
### Lernziele Wissen:
* Die Studierenden können wiedergeben, wie die automatisierte IA definiert wird. 
* Sie können die wichtigsten Schritte der automatisierten IA benennen und erklären. 
* Sie können Unterschiede und Gemeinsamkeiten zwischen der manuellen und der automatisierten IA zusammenfassen. 
* Die Studierenden sind in der Lage, zentrale Voraussetzungen, Chancen und Begrenzungen der automatisierten IA zu erläutern. 
### Lernziele Praxis: 
* Sie können praxisorientierte Literatur (z.B. Tutorials) zur automatisierten IA benennen. 
### Inhalte Wissen:
* Nennung von 2-3 Definitionen der automatisierten IA aus Grundlagentexten / Vorstellung wichtiger Schritte der automatisierten IA (ggf. Beispiel anhand eines Textes/Satzes, auf Basis welcher “Logik” dieser verarbeitet wird), v.a.
  * Zugriff, Sammlung und Einlesen von Daten
  * Bereinigung von Daten
  * Analyse von Daten
  * Validierung der Ergebnisse
* Erläuterung zentraler Gemeinsamkeiten und Unterschiede zwischen der automatisierten und der manuellen quantitativen IA, inklusive 
  * Gemeinsamkeiten:
    * Messung von textuellen oder visuellen manifesten Indikatoren für Schluss auf das Vorkommen latenter Konstrukte
    * Messfehler und Unsicherheit Bestandteil jeder Analyse
  * Unterschiede
    * Verständnis von Text (Umstrukturierung des Textes in numerische Daten vs. Interpretatione ganzer Textinhalte in ihrer originären Struktur) -> dadurch ist automatisierte IA z.T. noch voraussetzungsreicher
    * Art und Umfang des Einsatzes menschlicher Codierer:innen (meist graduelle Abstufung, wie stark Codierer:innen eingesetzt werden)
* Vorstellung der wichtigsten Annahmen automatisierter IA, inklusive 
  * “Text as data” approach, d.h. Umwandlung von Text in numerische Daten erlaubt sinnvolle Rückschlüsse auf Inhalte
  * “Bag of words” approach, d.h., Vernachlässigung von Wortkontext & -reihenfolge erlaubt sinnvolle Rückschlüsse auf Inhalte
  * Text repräsentiert latente Konstrukte, d.h. Messung manifester Indikatoren wie Feature-Frequenz zur Schätzung von latenten Konstrukten wie “politischem Bias” erlaubt (wenn auch nicht fehlerfrei) sinnvolle Rückschlüsse auf latente Inhalte
* Vorstellung der wichtigsten Chancen automatisierter Analysen, inklusive
  * Analyse von mehr Inhalten über Zeit, Länder, Sprachen hinweg
  * Kostengünstige Codierung großer Datenmengen
  * Reproduzierbarkeit von Analysen  
* Vorstellung der wichtigsten Begrenzungen automatisierter Analysen, inklusive 
  * Messfehler bei der Schätzung latenter Konstrukte
  * Begrenzte Validität, v.a. für Messung komplexer Variablen
  * Hoher Einfluss subjektiver Entscheidungen, etwa in Bezug auf Bereinigung oder Operationalisierung
### Inhalte Praxis:
* Verweis auf wichtigste Tutorials/Pakete zur automatisierten Inhaltsanalyse (s. Punkt Tutorials/Pakete)
## Lernziel 2: Datenzugriff
### Lernziele Wissen:
* Die Studierenden können benennen, warum die Verfügbarkeit und die wissenschaftliche sowie wirtschaftliche Relevanz von großen Datenmengen in den vergangenen Jahren massiv zugenommen hat (Stichwort: Big Data). 
* Die Studierenden können verschiedene Formen von Daten unterscheiden (insb. strukturierte vs. unstrukturierte Daten; Daten und Metadaten; Primär- und Sekundärdaten sowie Digital Trace Data).
* Sie können das Prinzip von Scraping und API-Calls sowie wichtige Datenarchive und Dienstleister zur Beschaffung von (Social Media-)Daten benennen. 
* Die Studierenden können die Potentiale sowie Limitationen der folgenden fünf Wege der Datenbeschaffung einordnen: Scraping, API-Calls, Datenarchive, externe Dienstleister sowie Zusammenarbeit mit Unternehmen. Dabei können sie insbesondere die Struktur, Vollständigkeit und ggf. Verzerrung der resultierenden Datensätzen sowie rechtliche und ethische Fragen der Beschaffungswege wiedergeben.
### Lernziele Praxis:
* Die Studierenden können eines oder mehrere gängige Pakete nutzen, um Daten über einen API-Call und/oder via Scraping zu beziehen.
* Die Studierenden sind in der Lage, offene Datensätze in gängigen Datenarchiven zu finden und auf diese zuzugreifen.
### Inhalte Wissen:
* Einführung
  * Veranschaulichung des weltweiten Datenwachstums in den vergangenen Dekaden und Nennung wichtiger Ursachen dieses Trends
  * Definition verschiedener Datentypen (insbes. strukturierte vs. unstrukturierte Daten; Daten und Meta-Daten; Primär-, Sekundärdaten und Digital Trace Data)
* Scraping
  * Darstellung der grundlegenden Idee des Scrapings
  * Einführung von HTML und CSS-Klassen
  * Demonstration des Scrapings unter Nutzung von CSS-Klassen und Crawling
  * Diskussion der Potentiale (insbes. Unabhängigkeit, Vollständigkeit) und Limitationen (insbes. mangelnde Übertragbarkeit des Codes, rechtlicher Hürden)
* API
  * Darstellung des grundlegenden Prinzips von APIs (insbes. REST-APIs)
  * Diskussion der Potentiale und Grenzen von APIs in der Forschung – insbesondere Datenstruktur, Metadaten, Vollständigkeit und potentieller Bias, Rating-Limits sowie Authentifizierung
  * Demonstration eines API-Calls über den Browser
* Datenarchive, externe Dienstleister und Kooperation mit Unternehmen
  * Darstellung der Relevanz der Sekundärdatenanalyse
  * Vorstellung und Differenzierung wissenschaftlicher Repositories (bspw.. Re3data, Datenbestandskatalog von GESIS, OSF), Datenarchive von Communities (bspw. kaggle) und Suchmaschine (bspw. Google Data Search) inklusive kritischer Einordnung rechtlicher Rahmenbedingungen und möglicher Probleme der Datenqualität auf diesen Plattformen.
  * Präsentation wichtiger externer Dienstleister für den Kauf von (Social Media-)Daten (bspw. Datasift)
  * Reflektion der Chancen und Risiken einer Kooperation mit Unternehmen
### Inhalte Praxis:
* Hands-on: API Calls
  * Grundlegende Einführung eines Get-Requests
  * Beschreibung der Authentifizierung bei einem externen Anbieter (bspw. Twitter, Google)
  * Datenbeschaffung via R-Packages (bspw. tuber oder rtweet)
  * ggf. Vorstellung von XML und JSON und Umwandlung via xml2 und jsonlite
  * ggf. Darstellung weiterer Parsingschritte
* Hands-on: Scraping
  * Identifikation von CSS-Selectors mit Browser-Plugins (bspw. Selector Gadget)
  * Laden des HTML-Codes einer Website
  * Extrahieren von spezifischem Text aus dem Code
  * ggf: Mehrere URLs mit einer Schleife scrapen
* Recherche und Download eines bestehenden Datensatzes aus einem wissenschaftlichen Repositorium (bspw. via _Re3data_)

## Lernziel 3: Einlesen und Formate von Daten
### Lernziele Wissen: 
* Studierende können gängige Dateiformate (z. B. vector, dataframe, tibble) in R oder Python benennen
* Sie können gängige Formate in denen Forschungsdaten (.csv, .json) und Text-Daten vorliegen (z. B. .csv, .txt) benennen und die Unterschiede zwischen ihnen erklären. 
### Lernziele Praxis: 
* Studierende können unterschiedliche Dateiformate und Arbeitsverzeichnisse selbständig anwenden. 
### Inhalte Wissen:
* Gängige Dateiformate in Python und R benennen und unterschiedliche Dateiformate erkennen
* Gängige Formate in denen Forschungsdaten wahrscheinlich vorliegen (z.B. Comma Separated, Excel von Inhaltsanalyse oder API) und Ressourcen häufig vorliegen (z.B. Diktionäre in .txt) erkennen
### Inhalte Praxis:
* Ein Arbeitsverzeichnis (Directory finden und benennen) selbständig benutzen
* Unterschiedlichen Dateiformate selbständig nutzen (einlesen, benennen, erste Informationen anzeigen) 
## Lernziel 4: Bereinigen und Transformieren von Daten
### Lernziele Wissen:
* Die Studierenden können verschiedene Formen der Repräsentation von Text wiedergeben, wie z.B. Document-Term Matrizen (DTM), andere Korpus Objekte, aber auch das tidy text-Format. 
* Die Studierenden können die wichtigsten Textbereinigungsschritte benennen.
* Sie können erklären, warum die Normalisierung von Text wichtig ist.
* Sie können den Einfluss der Wahl der Bereinigungsschritte auf die Analyse erläutern.
* Die Studierenden können die Grenzen der Textbereinigung im Allgemeinen sowie für die spezifischen Schritte beschreiben, z.B. anhand der kritischen Diskussion von Literatur.
### Lernziele Praxis:
* Die Studierenden können Textbereinigungs- und Transformationsschritte auf Daten anwenden.
* Sie können unterschiedliche Textbereinigungsschritten kritisch reflektieren und vergleichen.
### Inhalte Wissen:
* Vorstellung diverser Formen der Textrepräsentation:
  * tidy text-Format 
  * Document-Term Matrizen (DTM)
  * Korpus Objekte (Strings + Metadaten)
* Vorstellung grundlegender Textbereinigungsschritte, z.B.:
  * Tokenisierung von Text
  * Erkennung / Zusammenfügen von Features zu Collocations 
  * Entfernen von fehlenden Werten 
  * Entfernen von Interpunktion
  * Veränderung alle Großbuchstaben zu Kleinbuchstaben
  * Entfernen von Zahlen
  * Entfernen von unspezifischen Wörtern (z.B. Wörter mit ausschließlich/vornehmlich grammatikalischer/syntaktischer Funktion oder sehr häufige Wörter; stopwords)
  * Entfernen von sehr spezifischen Wörtern
  * Bestimmung der Textsprache(n) / Übersetzung
  * Stemming und Lemmatisierung
* Vorstellung von Bereinigungsschritten zum Umgang mit spezifischen Spuren der Internetkommunikation, z.B.:
  * Entfernen oder Umwandeln von Smileys/Emoticons/Emojis
  * Entfernen von Links
  * Entfernen von spezifischen Symbolen (z.B. # oder @)
* Diskussion und Demonstration der Auswirkung der genannten Schritte
* Verweis auf und Diskussion von Grundlagentexte
### Inhalte Praxis:
* Praktische Übungen der Implementierung von Textbereinigungsschritten
* Praktische Übungen um die Auswirkungen der Textbereinigungsschritte sichtbar zu machen (z.B. durch Vergleich von Häufigkeiten, Datensatzgröße, etc.) oder durch Durchführung eigener Experimente
## Lernziel 5: Datenanalyse
Wir empfehlen, entweder (A) Diktionäre oder (B) Supervised Machine Learning mit einfachen Algorithmen, wie z.B. Naives Bayes oder Logistische Regression zu behandeln. Teil dieses Lernziels ist darüber hinaus die Aneignung deskriptiver Textstatistikverfahren, die sowohl beim Fokus auf Diktionären als auch auf SML integriert werden können.

* Diktionäre: Diktionäre sind ein geeignetes Verfahren für Einsteiger*innen, mit wenig statistischen und/oder Programmierkenntnissen. Entweder können bereits bestehende Diktionäre angewendet oder eigene erstellt werden. 
* Supervised Machine Learning: SML ist besonders für Studierende geeignet, die bereits Erfahrungen in der manuellen Inhaltsanalyse haben (z.B. als Forschungsseminar, Bachelorarbeit). Da SML nah mit der Inferenzstatistik verwandt ist, können diese Vorkenntnisse beim SML schnell zu Erfolgserlebnissen führen. Für SML muss auf bestehende, codierte Datensätze zurückgegriffen werden (z.B. aus vorherigen Seminaren, öffentliche Datensätze, Forschungsprojekten der Dozierenden) 
## Textstatistiken
### Lernziele Wissen:
* Die Studierenden können basale Analyseverfahren benennen, um einen Text deskriptiv zu analysieren (z.B. Worthäufigkeiten, Co-Occurrences)
* Die Studierenden können die Aussagekraft der einzelnen deskriptiven Verfahren einschätzen und kritisch reflektieren.
### Lernziele Praxis:
* Die Studierenden können basale Verfahren der deskriptiven Textanalyse anwenden und auswerten. 
* Die Studierenden können die Ergebnisse der einzelnen Verfahren interpretieren.
### Inhalte Wissen:
* Empirische Studien mit Fokus auf Textstatistiken diskutieren
* Vorstellung der gängigsten Verfahren der deskriptiven Textanalyse (z.B. häufigste und wichtigste Wörter, Co-Occurrences und Keywords in Context ermitteln)
* Besprechen des Zipfschen Gesetzes und Plot des Zusammenhangs zwischen Rang und Worthäufigkeit
### Inhalte Praxis:
* Darstellung/Output der häufigsten und wichtigsten Wörter, z.B. als Wordcloud
* Zipfsche Verteilung plotten
* Co-Occurrences/ Keywords im Kontext
## Diktionäre
### Lernziele Wissen:
* Die Studierenden können das Prinzip der automatischen IA mit Diktionären wiedergeben.
* Die Studierenden können Vor- und Nachteile der automatischen IA mit Diktionären wiedergeben und die Grenzen des Verfahren benennen.
* Die Studierenden wissen, was Off-the-shelf Diktionäre sind und wie sie für das eigene Forschungsvorhaben angewendet werden können (Vor-/und Nachteile). 
* Sie kennen einige gängige Diktionäre (z.B. Sentiment-Analyse).
* Die Studierenden können Ansätze für die Erstellung und Validierung von Diktionären wiedergeben.
* Die Studierenden wissen was reguläre Ausdrücke sind.
### Lernziele Praxis:
* Die Studierenden können einen eigenen Datensatz mit Hilfe von Diktionären analysieren und kritisch reflektieren.
* Optional: Die Studierenden können ein eigenes Diktionär erstellen, anwenden und evaluieren.
* Studierende können einfache eigene reguläre Ausdrücke schreiben.

### Inhalte Wissen:
* Prinzip der Automatisierten IA mit Diktionären erklären.
* Gängige Off-the-Shelf Diktionäre zeigen
* Ansätze zur Erstellung von Diktionären besprechen (Basisliteratur und aktuelle Studien)
* Studien mit Diktionärsansatz diskutieren
* Reguläre Ausdrücke einführen

### Inhalte Praxis:
* Herunterladen, Einlesen und Anwenden eines Diktionärs in die Programmierumgebung mit einer Programmiersprache (R oder Python)
## Supervised Machine Learning
### Lernziele Wissen:
* Die Studierenden können das Prinzip der automatisierten IA mit Supervised Machine Learning wiedergeben.
* Die Studieren können ausgewählte SML Algorithmen verstehen (z. B. Naive Bayes).
* Sie können Vor- und Nachteile der automatisierten AI mit SML wiedergeben und die Grenzen des Verfahren benennen.
* Sie können einige gängige Ansätze und Forschungsfragen (z.B. Identifikation von Hassrede in Social Media) für die IA mit SML benennen und kritisch reflektieren.
* Sie können wiedergeben, worauf bei der Erstellung von Trainingsdaten zu achten ist und welche Problematik sich aus der Verwendung Datensätze Dritter ergeben kann.
### Lernziele Praxis:
* Die Studierenden können einen Bag-of-Words Classifier auf einem bestehenden Datensatz erstellen.
* Die Studierenden können die Analyseergebnisse auswerten und kritisch reflektieren.

### Inhalte Wissen:
* Empirische Studien mit SML diskutieren
* Prinzip und Teilschritte der computationale Textanalyse mit SML erklären
* Beispieldatensätze für Text Classifier erläutern
* Exemplarisch ein bis zwei Schätzfunktionen erklären
* Die Rolle der Trainingsdaten erklären
* Grenzen der AI mit SML erläutern

### Inhalte Praxis:
* Daten einlesen und aufteilen (Trainings und Testdaten)
* Bag-of-Words Features und Gewichtung wählen
* Algorithmus auswählen
* Classifier trainieren und evaluieren

## Lernziel 6: Validierung / Grenzen
### Lernziele Wissen:
* Die Studierenden können die Relevanz von Validierung beschreiben.
* Die Studierenden können verschiedene Formate der Validierung benennen (Konvergenz verschiedener Methoden; Vergleich mit manuellem Goldstandard; Übereinstimmung mit externen Events) und können gängige Kennwerte (Recall, Precision, F2) wiedergeben.
* Die Studierenden können einige Beispiele für Grenzen und Probleme der automatisierten Inhaltsanalyse wiedergeben.
* Die Studierenden können Tools zur automatischen Inhaltsanalyse, die in der Wirtschaft genutzt werden (beispielsweise für Social-Media-Analysen), evaluieren. Sie können einige Tools benennen und können Werbeversprechen mit Wissen über die verwendeten Verfahren kritisch einordnen.
### Lernziele Praxis:
* Die Studierenden können für ihre eigenen Analysen verschiedene Formate der Validierung (siehe oben) entwerfen.
* Die Studierenden können Recall, Precision, F2 bei Ihren eigenen Analysen berechnen. 
* Die Studierenden können die Grenzen und Probleme bei ihren eigenen Projekten reflektieren.
### Inhalte Wissen:
* Wie kann ich automatisierte Analysen validieren? Formate der Validierung: Konvergenz verschiedener Methoden; Vergleich mit manuellem Goldstandard; Übereinstimmung mit externen Events
* Empirische Studien und deren Validierungsschritte bzw. Studien mit Fokus auf Validierung diskutieren
* Wieso können automatisierte Methoden zu lokalen Modi konvergieren? Was ist das Problem & wie kann ich damit umgehen? Nicht-Reproduzierbarkeit: Grenzen entstehen nicht nur durch Validität, sondern auch durch Robustheit und Reliabilität 
* Tool aus der Wirtschafts kritisch einordnen, zum Beispiel Keyhole zur Social-Media-Analyse
### Inhalte Praxis:
* Gängige Kennwerte berechnen (Recall, Precision, F2)
* Programme zur Validierung von Analysen
* Grenzen der automatisierten Inhaltsanalyse bei eigenen Projekten: Validität, (Nicht-)Reproduzierbarkeit lokaler Modi, Black-Box Approaches, (Über-)Simplifizierung komplexer theoretischer Konstrukte (Beispiel: Diktionäre zur Messung von “Frames” nutzen); Fokus auf englischsprachige Texte; Bias in, Bias out
 
 
#Literatur
Vollständige Liste: https://www.zotero.org/groups/2454430/automatisierte_inhaltsanalyse/library

**Referenzen zu hier genannten Tutorials**

* Bail, C. (n.d.). Learning Materials (Day 3: Automated Text Analysis). https://compsocialscience.github.io/summer-institute/curriculum#day
* Clark, M. (2018). An Introduction to Text Processing and Analysis with R. https://m-clark.github.io/text-analysis-with-R/
* Gessler, T. (2020). Computational Text Analysis. http://theresagessler.eu/eui_cta/index.html
* Haim, M. (2020). wegweisR (Ep. V: Inhaltsanalyse). https://wegweisr.haim.it/
* Hase, V. (2021). Forschungsseminar: Text as Data. https://bookdown.org/valerie_hase/Github
* Hvitfeldt, E. & Silge, J. (2021). Supervised Machine Learning for Text Analysis in R. https://smltar.com
* Kuhn, M. & Silge, J. (2021). Tidy Modeling with R. Available at: https://www.tmwr.org/
* Markham, K. (kein Jahr). Python: pandas library (data analysis, manipulation, visualization) https://www.dataschool.io/start/
* Markham, K. (kein Jahr). Python: scikit-learn library (machine learning)
* https://www.dataschool.io/start/
* Niemann-Lenz, Julia: Daten-Akquise über APIs : https://xvariable.github.io/r_kompendium/docs/api/api_introduction.html
* Puschmann, C. (n.d.). Automatisierte Inhaltsanalyse mit R. http://inhaltsanalyse-mit-r.de/
* Sammlung verschiedener Data Collection Tools des Leibniz-Institut für Medienforschung Hans-Bredow-Institut: https://github.com/Leibniz-HBI/Social-Media-Observatory/wiki/Data-Collection-Tools 
* http://statseducation.com/Introduction-to-R/modules/tidy%20data/tidy-data/
* Silge, J., & Robinson, D. (2017). Text mining with R: A tidy approach (First edition). O’Reilly.
* Silge, J., & Hvitfeldt, E. (2021). Supervised Machine Learning for Text Analysis in R. https://smltar.com/
* Stoll, A. (2021): Workshop Machine Learning und Automatisierte Inhaltsanalyse
* https://ankekat1000.github.io/Workshop-ML-Automatisierte-Inhaltsanalyse/ und https://github.com/ankekat1000/Workshop-ML-Automatisierte-Inhaltsanalyse
* Unkel, J. (2020). Computational Methods in der politischen Kommunikationsforschung. https://bookdown.org/joone/ComputationalMethods/
* Van Atteveldt, W. (2019). Text Analysis in R. Workshop at University of Vienna. http://vanatteveldt.com/vienna-r-text-analysis/
* Walsh, M. (2020). Introducing an Interactive Textbook for Cultural Analysis with Python. https://melaniewalsh.org/intro-ca-jupyter-book/
* Watanabe, K., & Müller, S. (2021). Quanteda Tutorials. https://tutorials.quanteda.io
* Wiedemann, G., & Niekler, A. (2017). Hands-on: A five day text mining course for humanists and social scientists in R. Proceedings of the 1st Workshop Teaching NLP for Digital Humanities (Teach4DH@GSCL 2017), Berlin. https://tm4ss.github.io/docs/
