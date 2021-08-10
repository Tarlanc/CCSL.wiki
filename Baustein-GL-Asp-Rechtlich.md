# Baustein: Grundlagen - Aspekte - Rechtliche Aspekte
Quick Links: [Home](Home) | [Konzept Grundlagenveranstaltung](Konzept-Grundlagenveranstaltung) | [Bausteine](Bausteine)

## Bezeichnung: 
Rechtliche Aspekte

## Veranstaltung: 
CCS-Grundlagen

## Teilbereich: 
Aspekte

## Bearbeitet von: 
Julian Unkel

## Empfohlenes Studienniveau: 
BA

## Lernziele: 
* Bewusstsein für CCS-relevante Rechtsbereiche schärfen
* Handlungsmöglichkeiten bei Rechtsunsicherheit aufzeigen

## Voraussetzungen: 
Forschungsprozess kennen

## Querverweise: 
[Generelle rechtliche, technische und ethische Überlegungen](Baustein-GL-Einf-Ueberlegungen)

Dieser Baustein ist für alle Anwendungen und Methoden relevant.

## Inhalt: 
Rechtliche Aspekte können jeden Schritt des Forschungsprozesses betreffen. Allerdings ist die Rechtslage für Laien oft schwierig nachvollziehbar bis unüberblickbar, zumal gerade bei CCS-Methoden oft verschiedene Rechtsordnungen tangiert werden (Beispiel: Deutsche Forscherin erhebt mittels Cloud-Server in den Niederlanden Daten einer amerikanischen Plattform und überspielt diese zur Auswertung an einen chinesischen Cloud-Dienst). Der Baustein soll und kann daher nicht als Rechtsbelehrung dienen, sondern anhand typischer Anwendungsfälle das Problembewusstsein schärfen:

### 1) Erhebung und Verwendung der Daten von Drittanbietern
* Der wichtigste Rechtsbereich dürfte hier das Urheberrecht sein, unter das Web-Inhalte bzw. allgemeiner Daten von Drittanbietern fallen. Zugleich werden auch Nutzungs- bzw. Verwertungsrechte mit Bezug auf das Urheberrecht geregelt. Das Urheberrecht umfasst auch die Archivierung und Weitergabe von zu Forschungszwecken erhobenen Dritt-Daten. Für CCS besonders relevant sind zudem die Paragraphen zum Recht der Datenbankhersteller, da Online-Plattformen in der Regel als Datenbanken im Sinne des Urheberrechts eingestuft werden. Zudem kennt das Urheberrecht auch spezifische Schranken für die wissenschaftliche Forschung.
* Je nach Anwendungsfall können zudem Vertragsrechte (z. B. Gültigkeit der Terms of Services) sowie Persönlichkeitsrechte (z. B. Recht am eigenen Bild) relevant werden
* Use-Case: Web Scraping (siehe Klawonn 2020)
* Rechtsgültigkeit: Standort des Computers (Scraping aus Deutschland → deutsches Recht)
* Grundsätzliches Recht, "unwesentliche" Teile einer Datenbank zu scrapen (sogar unabhängig davon, ob dies in den Nutzungsbedingungen/ToS untersagt wird)
* Allerdings dürfen technische Sperren (z. B. robots.txt) nicht umgangen werden
* Schranken des Urheberrechts erlaubt für die Forschung u. U. auch die Erhebung wesentlicher Datenbankteile, allerdings unter bestimmten Voraussetzungen (Quellennennung) sowie eingeschränkter Archivierung/Zugänglichmachung
* Handlungsmöglichkeiten:
* Möglichst "offizielle" Zugänge (z. B. APIs) nutzen 
* Tools zum automatischen Auslesen von technischen Sperren nutzen (z. B. R-Package "polite", das automatisch robots.txt ausliest)
* Vor Datenerhebung nachfragen (aber: schlafende Hunde…)
* Veröffentlichung von Daten z. B. als Rehydrations-Datensätze
* Im Zweifel: Rechtsabteilung der Universität kontaktieren

### 2) Umgang mit Personendaten
* Bei der Erhebung bzw. Nutzung von Personendaten sind insbesondere Persönlichkeits- und Datenschutzrechte relevant. Die 2018 in Kraft getretene Datenschutz-Grundverordnung (DSGVO) regelt EU-weit einheitlich die Verarbeitung von personenbezogenen Daten. Daten sind personenbezogen, wenn diese sich auf direkt oder indirekt identifizierbare natürliche Person beziehen. Solche Daten müssen nach den Grundsätzen 1) Rechtmäßigkeit, 2) Zweckbindung, 3) Datenminimierung, 4) Richtigkeit, 5) Speicherbegrenzung und 6) Integrität und Vertraulichkeit verarbeitet werden. Personen haben zudem ein "Recht auf Vergessenwerden" und können die Löschung aller sie betreffenden Daten jederzeit einfordern, sofern keine gewichtigeren Gründe für deren Speicherung bestehen. Auch die DSGVO kennt spezifische Schranken für die wissenschaftliche Forschung (§27).
* Die Grundsätze können beispielsweise anhand eines spezifischen Forschungsvorhabens (z. B. Erhebung von Tracking-Daten) diskutiert werden. 
* Datenschutzrechte können Forschende zudem bei der Veröffentlichung von Daten/Ergebnissen vor Herausforderungen stellen. Hier bieten sich zwei Exkurse zur Anonymisierung von Personendaten an:
* Exkurs 1: Möglichkeiten der Anonymisierung von Personendaten: Hier können unterschiedliche Ansätze zur Anonymisierung von Personendaten (z. B. k-Anonymität; Differential Privacy/Plausible Deniability) vorgestellt und diskutiert werden
* Exkurs 2: De-Anonymisierung von personenbezogenen Daten: granulare digitale Verhaltensspuren können auch in anonymisierter Form z. B. durch Kombination mit anderen Daten zur Identifikation von Einzelpersonen genutzt werden. Diese Problematik kann anhand von Beispielen (z. B. Netflix-Datensatz: Narayanan & Shmatikov 2008) diskutiert werden
* Handlungsmöglichkeiten:
* Rücksprache mit Datenschutzbeauftragten der Universität halten
* Verfahren zur Anonymisierung von Datensätzen nutzen
* Verfahren zur Synthetisierung von Daten nutzen
* Möglichkeiten zur sicheren und DSGVO-konformen Speicherung von Forschungsdaten aufzeigen (z. B. universitätseigene Infrastruktur)

### 3) Nutzungsrechte und Lizenzierung von Software 
* Da CCS die Nutzung, aber auch (Weiter-)Entwicklung von Skripts und Software umfasst, ist es sinnvoll, sich mit dem Komplex Softwarelizenzen auseinanderzusetzen – nicht zuletzt zum Schutz des eigenen geistigen Eigentums und der Sicherstellung der Weiterverwendbarkeit von in institutionellen Zusammenhängen erstellter Software
* Im Sinne einer offenen & transparenten Wissenschaft sollten insbesondere Open-Source-Lizenzen (z. B. MIT, GNU GPLv3) vorgestellt und thematisiert werden
* Zugleich ist auch hier darauf hinzuweisen, je nach Anwendungsfall Rechtsexpertise (z. B. über die Universitäten) hinzuzuziehen, um Problemfälle (siehe z. B. Vendome et al., 2018) zu vermeiden

## Didaktik: 
* Beispiel (z. B. konkreter Fall oder Stellungnahme des RatSWD zur DSGVO) einführen und Fish-Bowl-Diskussion oder Podiumsdiskussion mit vorab verteilten Rollen abhalten
* Hypothetische Forschungsszenarien diskutieren und mögliche tangierte Rechtsbereiche sammeln
* Bei konkretem Anwendungsbezug: Rechtsexpert:innen (z. B. auf Universitätsebene) einladen

## Zeitbedarf: 
45-90 min

## Lehrmaterialien: 
* 

## Mögliche Übungen: 
* 

## Mögliche Prüfungsleistung:
* Im Rahmen von Scraping-Übungen: rechtskonformes Vorgehen bewerten (Rücksichtnahme auf robots.txt, Sparsamkeit der Datenerhebung)
* Anonymisierung eines (fiktiven) Personendatensatzes

## Literatur: 
* Bodó, B., Helberger, N., Irion, K., Zuiderveen Borgesius, F. J., Möller, J., van de Velde, B., Bol, N., van Es, B., & de Vreese, C. H. (2018). Tackling the algorithmic control crisis—The technical, legal, and ethical challenges of research into algorithmic agents. Yale Journal of Law and Technology, 19(1), 133–180.
* Klawonn, T. (2020). Urheberrechtliche Grenzen des Web Scrapings. SSRN, 1–7. https://doi.org/10.2139/ssrn.3491192 
* Narayanan, A., & Shmatikov, V. (2008). How To Break Anonymity of the Netflix Prize Dataset. ArXiv:Cs/0610105. http://arxiv.org/abs/cs/0610105 
* RatSWD. (2015). Stellungnahme des Rates für Sozial- und Wirtschaftsdaten zu ausgewählten Punkten des aktuellen Entwurfs der EU-Datenschutz-Grundverordnung (DSGVO). RatSWD. Rat für Sozial- und WirtschaftsDaten. https://www.konsortswd.de/wp-content/uploads/RatSWD_Stellungnahme_EUDSGVO.pdf 
* Vendome, C., German, D. M., Di Penta, M., Bavota, G., Linares-Vásquez, M., & Poshyvanyk, D. (2018). To distribute or not to distribute?: Why licensing bugs matter. Proceedings of the 40th International Conference on Software Engineering, 268–279. https://doi.org/10.1145/3180155.3180221 
