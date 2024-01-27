# Datenmanagementplan

### 1 Administrative Daten

### 2 Verantwortlichkeiten

### 3 Datenmanagement

       3.1 Datenerhebung

       3.2 Datenspeicherung und Datenzugriff

       3.3 Datendokumentation und Metadaten

       3.4 Data Sharing



# 1 Administrative Daten

ProjektID: TeamCMAsterBIDS2023

Projektname: CALICO-MA

Projekttitel: CAncer LIfe COst in Massachusetts

Projektbeschreibung:
Die Daten werden werden primär im Rahmen des Studiengangs "Biomedizinische Informatik und Data Science" im Wintersemester 2023/2024 bzw. in dem Modul "Datenmanagement & Archivierung" erhoben und ausgewertet. Vor diesem Hintergrund hat die Auswertung eines rein synthetischen Datensatzes keinen Nutzen.

...

Projektlaufzeit: 01/2024 - 03/2024

Forschungsförderer und -programm bzw. Eigenfinanzierung: Für das Projekt besteht keine Förderung. Die Finanzierung erfolgt über eine Eigenfinanzierung der Teilnehmer im Rahmen des Moduls "Datenmanagement & Archivierung" des Studiengangs "Biomedizinische Informatik und Data Science" im Wintersemester 2023/2024.

Studienleiter (Prinicipal Onvestigator:
- Hanitra Szymanowski
- Monica Espitia Garcia
- Gunnar Schmidt
- Maximilian Glienke, ORCID: 0000-0002-6051-4404

Zuständige Ethikkomission:
Ethik-Komission II der Universität Heidelberg
Medizinische Fakultät Mannheim
Haus 42 - Ebene 3
Theodor-Kutzer-Ufer 1-3
68167 Mannheim

Relevante Policies:
Open-Access-Policy in Bezug auf die Publikation der Daten (https://www.bib.uni-mannheim.de/lehren-undforschen/publizieren-und-open-access/open-access-policy/)
Research Data Policy der Universität Heidelberg in Bezug auf das Management der Forschungsdaten (https://www.uni-heidelberg.de/de/universitaet/das-profil-der-universitaet-heidelberg/gute-wissenschaftliche-praxis/research-data-policy

Zu beachtende Vorgabe von Dritten: 
Nicht vorhanden.

Geplantes Publikationsdatum: 
03/2024

Geplante Kosten:

Datum der Erstellung/Änderung DMP, Version: 25.01.2024, Version 1.0

# 2 Verantwortlichkeiten



# 3 Datenmanagement

Wir verweisen explizit auf die Tatsache, dass unsere ursprünglichen Daten aus einem öffentlich zugänglichen Datenset mit rein synthetischen bestehen (https://github.com/synthetichealth/synthea). Für die weitere Beschreibung des Datenmanagements gehen wir allerdings davon aus, dass es sich um erhobene Patientendaten aus deutschen Universitätsklinika handelt, die in den zugehörigen Datenintegrationszentren (DIZ) vorliegen und im Rahmen eines multizentrischen, retrospektiven Forschungsprojekts ausgewertet werden.

In den verwendeten Forschungsdatenrepositorien der beteiligten DIZ liegen liegen die Daten pseudonymisiert vor. Die Pseudonyme werden aus den eindeutigen Master-Patient-Indices (MPI) im jeweiligen KIS durch ein sogenanntes Einweg-Hash Verfahren erzeugt, sodass eventuelle Kollisionen erkannt aber Patienten in keinem Fall re-identifiziert werden können. Die personenbezogenen Daten im KIS der beteiligten Zentren unterliegen deren lokalen Datenschutzmaßnahmen. Die in den Abfragen gewonnen, aggregierten und anonymisierten Daten werden für 10 Jahre gespeichert und anschließend gelöscht.

### 3.1 Datenerhebung
Prinzipiell wurden die verwendeten Daten von den Patienten zur Diagnostik und Therapie zur Verfügung gestellt. Die Patienten haben einer wissenschaftlichen Auswertung nicht ausdrücklich zugestimmt. Einer Verwendung dieser Daten kann aus nachfolgenden Gründen dennoch zugestimmt werden.
* Die nachträgliche Einholung einer Einwilligung wäre aufgrund der Patientenzahl nur mit unverhältnismäßig personellem und finanziellem Aufwand möglich.
* Das wissenschaftliche Interesse ist aufgrund der volkswirtschaftlichen Bedeutung und der erheblichen individuellen und sozioökonomischen Belastung sehr hoch. Universitätskliniken sind nach §4 (1) Universitätsklinika-Gesetz neben der Krankenversorgung zu Forschung und Lehre als Hoheitsaufgabe verpflichtet. Vergleichbare Passagen finden sich auch in anderen Landesgesetzen, z.B. §5 (1) Gesetz für die hessischen Universitätskliniken.
* Die genannten wissenschaftlichen Fragestellungen lassen sich mit anderen Methoden nicht beantworten
* Die in Artikel 16, 18 und 21 der Verordnung (EU) 2016/679 vorgesehenen Rechte der betroffenen Personen gemäß §13 (4) Satz 1 LDSG BW können daher als beschränkt angesehen werden
* Die Informationen der betroffenen Personen gemäß §13 (4) Satz 2 LDSG BW kann aufgrund des unverhältnismäßigen Aufwandes nicht erfolgen.

Das oben dargestellte Vorgehen unterliegt dem einheitlichen MIRACUM Datenschutzkonzept, das an allen Standorten des MIRACUM-Konsortiums von den jeweiligen Datenschutzbeauftragten akzeptiert wurde. Insbesondere garantiert das MIRACUM-Datenschutzkonzept eine k-anonyme Auswertung, sodass in keinem Fall eine Re-Identifikation aus Ergebnissen erfolgen kann. In dieser Studie findet kein Record-Linkage über Standorte hinweg statt, die Pseudonyme im lokalen DIZ werden nur lokal zur Zusammenführung der Daten individueller Patienten während der Analyse genutzt. 


### Beschreibung der zu erhebenden Forschungsdaten

### Verarbeitungsschritte der Rohdaten und Datenanalyse

### Maßnahmen zur Qualitätssicherung

## 3.2 Datenspeicherung und Datenzugriff

### Datenorganisation inklusive Versionierung

### Datenerhaltung

### Zugriffssicherheit

## 3.3 Datendokumentation und Metadaten

## 3.4 Data Sharing 

### Publikation, Verfügbarmachung der Daten
Die Ergebnisse des Vorhabens sollen in Fachzeitschriften publiziert und diskutiert werden. Hinsichtlich der Autorenschaften werden die Empfehlungen guter wissenschaftlicher Praxis der Deutschen Forschungsgesellschaft (DFG) berücksichtigt.

### Langzeitarchivierung
Alle Auswertungen im Rahmen des RECUR-Projektes müssen mit dem Ziel der Reproduzierbarkeit von Forschungsergebnissen wiederholt ausgeführt werden können. Da die notwendigen Daten nicht zentral gespeichert werden, muss in den einzelnen DIZ gewährleistet werden, dass temporär für Auswertungen generierte Datensätze eines Zeitpunktes auch mindestens drei Jahre nach Projektlaufzeit identisch bereitgestellt werden können. Die wird entweder durch nochmalige Ausleitung zu einem vergangenen Zeitpunkt oder durch Bereitstellung archivierter Datensätze ermöglicht. Damit ist es möglich, Anpassungen (auch: fehlerhafte Auswertungen) und Erweiterung der Auswertungsalgorithmen durchzuführen oder Follow-Up-Kohorten zu vergleichen. Verantwortlich für die Archivierungen sind die jeweiligen DIZ. 
