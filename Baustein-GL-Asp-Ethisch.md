# Baustein: Grundlagen - Aspekte - Ethische Aspekte
Quick Links: [Home](Home) | [Konzept Grundlagenveranstaltung](Konzept-Grundlagenveranstaltung) | [Bausteine](Bausteine)

## Bezeichnung: 
Ethische Aspekte

## Veranstaltung: 
CCS-Grundlagen

## Teilbereich: 
Aspekte

## Bearbeitet von: 
Mario Haim

## Empfohlenes Studienniveau: 
BA

## Lernziele: 
* Relevanz und Tragweite von Ethik erkennen
* systematische Analyse ethischer Aspekte von CCS-Anwendungen
* insbes. Kritikkompetenz

## Voraussetzungen: 
* Forschungsprozess kennen

## Querverweise: 
Aufbauend auf: [Generelle rechtliche, technische und ethische Überlegungen](Baustein-GL-Einf-Ueberlegungen)

Dieser Baustein ist für alle Anwendungsbereiche und alle Methoden relevant.

## Inhalt: 
Es gibt zahlreiche Kategorisierungen und Prinzipien, wonach ethische Aspekte für CCS (aber auch: für Informatik, für maschinelles Lernen, für "big data", für "AI") kategorisiert und diskutiert werden (können). Dabei geht es einerseits um Kritikkompetenz, um bestehende Anwendungen bewerten zu können, andererseits darum, im Designprozess neuer Anwendungen entsprechende Kategorien anwenden zu können. Hier wird einer Dreiteilung an Aspekten gefolgt, die sich im Kern an die 2021 veröffentlichten EU-Richtlinien (siehe Literaturempfehlungen) anlehnt.

### 1) Der Mensch steht im Mittelpunkt
* Als "human autonomy" wird als leitendes Kriterium die Fokussierung und Ausrichtung aller Aspekte auf die menschliche Hoheit über Daten, Prozesse, Entscheidungen und (mögliche) Folgen verstanden. Der Mensch/User/Betroffene steht im Mittelpunkt aller (Design-)Entscheidungen, nicht die techn. Machbarkeit oder das Geschäftsinteresse.
* Eine Manifestierung dessen ist im Datenschutz beobachtbar -- der Mensch soll die Hoheit über seine Daten behalten (Negativ-Beispiel: myPersonality project)
* Eine weitere Manifestierung ist in der Diskussion um Datensicherheit beobachtbar -- die Möglichkeit, (personenbezogene) Daten könnten in "falsche" Hände geraten, soll unterbunden werden. Dazu zählen Überlegungen nach lokalen oder Cloud-basierten Diensten aber auch Fragen des Daten- und Verarbeitungsstandorts (zB Deutschland vs. EU vs. anderswo).
* Zentraler Bestandteil dieses Aspekts ist ferner die Information über algorithmische Entscheidungen und die Möglichkeit, sich davon auszunehmen -- Consent & Debriefing sind also essenziell.

### 2) Moral als Leitfigur
* Zentrale Leitfigur für die Bewertung und Entwicklung von CCS soll die Moral sein. Moral beschreibt die Gesamtheit gegenwärtig geltender Normen und Werte. 
* Daraus leitet sich ab, dass CCS (oder auch: "AI") fair sein muss. Dabei gibt es zwei teilweise konkurrierende Verständnisse von Fairness -- einerseits kann fair "neutral" bedeuten, andererseits kann fair "Ungleichheiten ausgleichen" bedeuten. Generell wird an zahlreichen Stellen in der Diskussion um "ethical AI" betont, dass das übergeordnete Ziel menschliches Wohlbefinden sein soll. Daraus lassen sich auch praktische Richtlinien ableiten, insbesondere für die Wahl und Aufbereitung von Trainingsdaten und das Feature Engineering.
* Moral als Leitfigur gibt ferner vor, CCS (und "AI") danach zu bewerten, inwiefern aktiv Schaden vorgebeugt wird. Als Beispiel dafür kann mitunter die Diskussion um das sogenannten Fake-News-Experiment von Wolfgang Schweiger herhalten (vgl. etwa https://zipar.org/commentary/fake-news-experiment-in-der-ard-doku-ausser-kontrolle/). 
* Moralisch ist ferner, Individuen als reflexionsfähig und entscheidungswillig zu verstehen. Richtlinien für "ethical AI" enthalten entsprechend immer wieder Hinweise darauf, so getroffene Entscheidungen zu kennzeichnen, explizit zu machen und sie weitestmöglich auch zu erklären. Dazu zählt also nicht nur der Hinweis, dass, sondern auch wie, also auf Basis welcher Daten und welcher Logik und mitunter auch welcher Modelle, algorithmische Entscheidungen getroffen werden. 
* Im wissenschaftlichen Kontext möglicherweise noch mehr als im industriellen Rahmen umfasst Moral auch den Ruf nach entsprechender Redlichkeit. Gerade im Rahmen wissenschaftlicher Forschung soll hier ein höherer Standard angesetzt werden als dies möglicherweise in anderen gesellschaftlichen Bereichen der Fall ist. Nennenswert ist dabei insbesondere die moralische Vertretbarkeit von Praktiken der Datengenerierung (vgl. etwa die Diskussion um MTurk oder die Entstehungsgeschichte einiger frei verfügbarer Datensätze, etwa den OKcupid-Datensatz), diversen Labelling-Praktiken (z.B. in der Social-Bot-Forschung oder der Erstellung von Datensätzen) und der Experimentalforschung (vgl. etwa die Diskussion um die Emotional-Contagion-Forschung, https://www.pnas.org/content/111/24/8788).

### 3) Kontrolle ist besser als Vertrauen
* Ethik wird nicht selten als (notwendiges) Anhängsel des eigentlichen Vorhabens verstanden. Um diesem beiläufigen Dasein adäquat zu begegnen, verweisen zahlreiche Leitlinien darauf, auf entsprechende Kontrollmechanismen zu setzen.
* In der Wissenschaft sind derartige Mechanismen insbesondere in Form von sogenannten Advisory/Review Boards institutionalisiert (IRB, IAB). Zahlreiche Universitäten, aber auch einige Fachgesellschaften, verfügen über solche Stellen, die sich als Ansprechpersonen andienen. Bei CCS ist hierbei jedoch nicht immer die technologische Expertise vorhanden.
* Alternativ werden deshalb (nicht zuletzt in der Industrie) Expert:innengremien geschaffen, die das ethische Design entsprechender (AI-)Anwendungen überwachen sollen. Dabei wurde wiederholt auf die notwendige Diversität dieser Gremien hingewiesen. Diese ist, etwa mit Blick auf die Geschlechterverteilung, jedoch nur schwerlich sicherzustellen. 
* Eine zusätzliche Schwierigkeit bei der Bildung ausreichend diverser Expert:innengremien liegt dabei darin, dass die in diesem Feld zentralen "Ausbilder" die wenigen bekannten Firmen sind. Google, Amazon, Facebook, Apple und Microsoft, aber auch Alibaba, Baidu und Tencent, prägen somit zu großen Teilen das ethische Verständnis, das diese Expert:innen teilen. Deutlich wird das etwa in der Netflix-Dokumentation "The Social Dilemma".


## Didaktik: 
* Ethik ist kein Schema F. Vielmehr ist es ein von diversen (auch kulturellen und sozialen) Einflüssen geprägtes Feld, in dem sich Schranken und Schienen diskutieren lassen, innerhalb derer sich Handlungsoptionen und -empfehlungen ergeben. Für die Studierenden gibt es nicht immer nur die eine "richtige" Antwort. Gleichzeitig ist die Ethik mitunter so "schwammig", dass gerade Bachelor-Studierende froh/dankbar um stärkere Meinungen sind. Unsere Empfehlung an der Stelle ist daher, Ethik als breites Diskussionsfeld zu vermitteln, mitunter aber seine eigene Meinung klar positioniert wiederzugeben (natürlich dem journalistischen Kennzeichnungs- und Trennungsprinzip zwischen Nachricht und Meinung folgend). 
* Beispiel einführen und Fish-Bowl-Diskussion oder Podiumsdiskussion mit vorab verteilten Rollen abhalten
* Beispiele diskutieren (zB entlang der eingeführten Prinzipien)
* Ethisch aufgeladene Forschungsfrage (zB in Anlehnung an die Schweiger-Studie) einführen und in der Diskussion ethisch vertretbares Forschungsdesign erarbeiten lassen
* Expert:innengremium spielen (das mit einem Fall konfrontiert wird)

## Zeitbedarf: 
* 45-90 min

## Lehrmaterialien: 
Fallbeispiele der SICSS’19:
* https://www.youtube.com/watch?v=75qv8d8SXW0
* https://sicss.io/2019/boston/schedule 

## Mögliche Übungen: 
* Diskussion in Gruppen über konkreten Fall

## Mögliche Prüfungsleistung:
* Bewertung eines Forschungsdesigns oder Anwendungsfalls
* Prinzipien/Kriterien definieren/diskutieren

## Literatur: 
* Crawford, K. (2021). Atlas of AI. Yale University Press.
* EU Ethics Guidelines for Trustworthy AI
* Greene, D., Hoffmann, A. L., & Stark, L. (2019). Better, nicer, clearer, fairer: A critical assessment of the movement for ethical artificial intelligence and machine learning. Hawaii International Conference on System Sciences. https://doi.org/10.24251/HICSS.2019.258 
* Lo Piano, S. (2020). Ethical principles in machine learning and artificial intelligence: Cases from the field and possible ways forward. Humanities and Social Sciences Communications, 7(9), 1-7. https://doi.org/10.1057/s41599-020-0501-9 
* Müller, V.C. (2020). Ethics of Artificial Intelligence and Robotics. Stanford Encyclopedia of Philosophy. https://plato.stanford.edu/entries/ethics-ai/ 
* UNESCO Recommendations on the Ethics of AI
