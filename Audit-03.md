# Fragestellung zum Audit 03

+ Weiterentwickelte Projektrisiken, Typen von Projektrisiken können beispielsweise sein:
+ Architekturell
+ Kommunikation / Interaktion von Anwendungsobjekten
+ Technisch
+ Kompetenzorientiert
+ Begründung der Auswahl der PoCs, dazu, wie gut sie die Projektrisiken abdecken und auch Feedback zu Code, Feedback zu Spezifikation der PoCs
Deliverables für den 3. Audit (Projektplan)


# Inhalt
+ [Risiken und PoCs iteration # 2](#risiken-und-poCs-iteration--2)
+ [Erfordernisse und Anforderungen](#erfordernisse-und-anforderungen-use-case-relevant)
+ [(Iterierte) Modellierungen](#iterierte-modellierungen)




# Risiken und PoCs iteration # 2
# 1. Risiken
## **1.1. Kompetenzorientierte Risiken**

### 1.1.1. Keine Erfahrung mit dem Vorgehen Rapid Contextual Design

Das gewählte Vorgehensmodell RCD basiert auf dem Vorgehensmodell Contextual Design und hat das Ziel den Benutzer so früh wie möglich in Designprozess zu involvieren und gleichzeitig bestehende gewöhnliche Organisationsmethoden und Abläufe zu behalten. Eine Zentrale Rolle bei der Durchführung dieses Vorgehensmodells spielen Contextual Inquiries und Interpretation der Interview, Erstellung von Affinitätsdiagrammen, Paper-Prototypes und Mockup Design und deren Tests. 

Da das gewählte Vorgehensmodell und die benutzten Methoden zum Teil für die Teammitglieder neu sind, werden zusätzliche Ressourcen für die Auseinandersetzung mit den Techniken des RCD geplant. 

### 1.1.2. Erstellung eines Affinity Diagrams

Aufgrund der vorgegeben Team Größe von zwei Personen ist es uns nicht möglich ein qualitativ Hochwertiges AD zu erarbeiten. Nach unserem Vorgehensmodell [Rapid Contextual Design - Lightning Fast][1] sind mindestens 4 Personen erforderlich. Hier entsteht das Risiko, dass potentiale unerkannt bleiben. Sollte das Interesse an dem Projekt steigen muss u.a. dieser Schritt integriert werden.

### 1.1.3. keine Erfahrung mit Implementierung der interaktiven Systeme für Menschen mit Behinderung

Einer der Fokuspunkten des zukünftigen Systems ist die Implementierung einer Funktion, die den Menschen mit Behinderung einen Zugang zum Angebot zu der Kölner Artothek ermöglicht. 
Eine solche implementierung erfordert spezielles Wissen/Erfahrung in dem Bereich, was zu dem Zeitpunkt der Projektplanung nicht vorhanden ist. 
Um die geplante Funktionen umzusetzen, werden die Ressourcen um die tiefere Einarbeitung in die Algorithmen, Techniken und bestehende Bibliotheken vorgesehen. 

### 1.1.4. wenig Erfahrung mit Implementierung der GUI mit Flutter Framework 

Da das Ziel des Projektes die Nutzbarkeit und Bedienbarkeit des Arthothek-Ausleihservices zu verbessern, und eine barrierefreie Reservierung und Ausleih eines Werkes der Artothek Köln zu ermöglichen, spielt eine hochqualitative graphische Oberfläche eine sehr große Rolle. Dafür muss das System plattformübergreifend und responsive entwickelt werden. Dafür hat sich das Team für das Flutter Framework entschieden, das dem Nutzer die Möglichkeit anbietet, die Applikation als eine Webapplikation, native Anwendung für iOS oder Android zu benutzen.  

Aufgrund mangelnder Erfahrung der Teammitglieder mit dem Flutter Framework und der Programmiersprache Dart könnten unerwartete Fehler entstehen. Da die Teammitglieder nur wenig Erfahrung mit dem Framework haben, werden für die tiefere Einarbeitung in das Framework zeitliche Ressourcen geplant.  


## **1.2. Risiken in der Projektdurchführung**
 
### 1.2.1. das Ausfallen einer der Teammitglieder

Eine durchgehende Leistung beider Teammitglieder spielt bei einer Teamgröße von zwei Personen eine sehr große Rolle. Falls ein Teammitglied nicht in der Lage ist, für einen bestimmten Zeitraum seine/ihre Aufgabe durchzuführen, besteht ein großes Risiko, dass das ganze Projekt scheitert und das der Projektplan nicht eingehaltet werden kann.

Um dieses Risiko zu minimieren, wird es vorgesehen, einige Methoden aus dem Vorgehensmodell zu entfernen (wie Beispielsweise: die Anzahl an Interviews/Tests zu verringern), um den Aufwand zu reduzieren und trotzdem zu dem Projektende eine gute Leistung zu bringen.  

## **1.3. Risiken aus der Domäne**

Eine erfolgreiche Durchführung des Projektes hängt unter anderem von der Kommunikation des Teams mit dem wichtigen Stakeholder - Artothek. Die Information, die das Team aus den Treffen mit der Artothek gewinnt, sind sehr wertvoll. Andere Quellen können diesen Informationsgewinn nur hinreichend ersetzen. Ein nicht zu unterschätzendes Risiko ist daher das Scheitert der Kooperation und kommunikation mit der Artothek 

## **1.4. Architekturellen Risiken**

### 1.4.1. Kommunikation mit Datenbank

Eine erfolgreiche Nutzung des Systems ist nur dann möglich, wenn eine Datenbank-Instanz erreichbar ist. Wenn dies nicht der Fall ist, besteht die Gefahr, dass es zum kompletten Verzicht der Systemnutzung führt.

## **1.5. Technischen Risiken**

### 1.5.1. Plattformübergreifende Implementierung der GUI mit Flutter Framework 

Eine plattformübergreifende App-Entwicklung der Benutzeroberfläche kann mit dem Flutter Framework entwickelt werden. Dies soll ermöglichen, einer der wichtigsten Ziele des Projektes: 

"Reduzieren des Aufwandes und der Barrieren bei Reservierung und Ausleih eines Werkes der Artothek Köln"

 zu erreichen.
Wenn die Implementierung mit Flutter Framework nicht dazu führt, dass die Applikation auf den mobilen und Web Plattformen (wie in der Dokumentation angekündigt ist) funktioniert, stellt es für die Projektdurchführung ein großes Risiko dar.


### 1.5.2. Nutzung einer mobilen Anwendung unterwegs

Wenn der Nutzer dem System erlaubt mobile Daten zu nutzen kann eine Suche und der Werkauswahl einen hohen Datenvolumenverbrauch verursachen, um dies zu vermeiden sollen die Maßnahmen zur Regulierung der Datenvolumen ergriffen werden. 
Falls es zu dem Fall kommt, dass der Nutzer unterwegs das System mit mobilen Daten benutzt, sollen die Bilder der Werke nicht in einer hohen Auflösung angezeigt werden. 
Dafür müssen für jedes Werk Bilder mit unterschiedlichen Auflösung(hoch, niedrig) in der DB gespeichert werden und je nach der Verbindungsart des Clients ein passendes Werkbild zur Verfügung stellt.


### 1.5.3. Internetausfall
Eine stabile Internetverbindung ist für erfolgreiche Nutzung des Systems vorausgesetzt, dennoch ist ein Ausfall der Internetverbindung, insbesondere unterwegs möglich. Um zu vermeiden, dass es zu einem negativen Erlebnis durch die Nutzung des Systems kommt, soll System die Favoriten, den den Letzten Suchverlauf & und x-Werke ensprechended des K-Nearest Neighbor (KNN) -Algorithmus cashen.


### 1.5.4. Ein gleichzeitiger Zugriff auf ein Datenbankobjekt

Mehrere Nutzer versuchen eine Änderung an einem Datenbankobjekt durchzuführen. Dies führt zu Problemen und inkonsistenzen der Datenbestände. Ein solches Risiko kann durch die parallele Transaktionsverarbeitung verhindert werden, die ein gleichzeitiger Zugriff auf ein Datenbankobjekt blockiert.

## **1.6. Potenzielle Risiken bei der Realisierung der Sprachsteuerung:**

### 1.6.1. Kommunikation mit Sprachsteuerungdienst
Um einen Zugang zu dem System für möglichst breites Publikum zu gewährleisten ist es eine Sprachsteuerung im System vorgesehen. Die Dialogflow API versteht eine natürliche Sprache und ermöglicht eine Speech-to-Text Umwandlung, sodass auch die Nutzer mit Behinderung das System bedienen können. Es ist durchaus möglich, dass der Nutzer einen unbekannten "Befehl" an das System abgibt, der von dem Dienst nicht erkannt wird oder das die "Befehle" nicht zu gewünschtem Ergebnis führen. 


### 1.6.2. Komplikationen bei der Nutzung Speech to Text Anfragen in Web Applikation

Mobile Geräte verfügen über eine in das Betriebssystem integrierte Speech to Text Funktion. Damit wird die Stimme des Nutzers auf dem Smartphone ausgewertet und als Text an einen Web Service weitergeleitet, der für die richtige Zuordnung der Sprachbefehle verantwortlich ist. 

Die Aufzeichnung der Stimme auf einem Rechner (in der Webapplikation) hat eine größere Datenmenge, die an den Web Service übertragen werden müssen als Folge.  Es wird keinen Text, sondern eine Aufzeichnung gesendet, die dann mithilfe des externen Dienstes in textuelle Form weiterverarbeitet wird.  

Dadurch kann noch einen zusätzlichen Aufwand bei der Speech to Text Umwandlung auf Dienstseite berechnet werden, was zu den höheren Kosten des externen Webdienstes führen kann. 

# 2. PoCs

## 2.1. GUI Implementierung

### Spezifikation: 
Eine plattformübergreifende App-Entwicklung der Benutzeroberfläche kann mit dem Flutter Framework entwickelt werden.
Der Nutzer hat die Möglichkeit die Applikation als eine Webapplikation, native Anwendung für iOS oder Android zu benutzen. Der Softwareentwickler bereitet dafür eine einzige Codebasis, fertiggestellt in der objektorientierten Programmiersprache - Dart.  Die Daten, die für das User Interface notwendig sind, werden mittels eines Web Dienstes zu Verfügung gestellt.

### Exit-Kriterien:
Code ist auf einer mobilen Plattform und auf einer Web Applikation mit gleichen Funktionsumfang ausführbar.

### Fail-Kriterien: 
Code ist auf einer bestimmten Zielplattform nicht kompilierbar/ beinhaltet nicht den vollen Funktionsumfang. Somit ist die Wiederverwendbarkeit der Applikation auf anderen Plattformen nicht gegeben und das Ziel des Projektes nicht erreicht. 

### Alternative Lösungsmöglichkeiten:
Im Misserfollgsfall wird zu einem React Native (Javascript basiert) Framework ausgewichen, das auch eine plattformübergreifende Entwicklung unterstützt. Unter anderem ist noch eine weitere, allerdings eine Lösungsmöglichkeit vorgesehen : eine responsive GUI auf Webbasis. 

## 2.2. Implementierung der Sprachsteuerung

### Spezifikation: 
Die von dem Nutzer gesendete Sprachaufzeichnung wird an Dialogflow gesendet. Die Sprachaufzeichnung wird von dem Dialogflow als Intent erkannt und entsprechend gekennzeichnet (label). Das Ergebnis wird an den Aufrufer gesendet. Die Applikation macht eine entsprechende Backend Anfrage, bekommt das Ergebnis und stellt die Daten graphisch dar. 

### Exit Kriterium: 

Die von dem Nutzer gesendete Sprachnachricht wird korrekt erfasst: dem richtigen Intent weitergegeben, was zu der Ausführung einer gewünschten Funktion führt.

### Fail Kriterien: 
- Erkennt einfache Sätze/Konversationen nicht
- Korrekte Sprachnachrichten werden vom Dialogflow nicht erkannt und keinem Intent zugeordnet.
- Zwei gleiche Aufzeichnungen führen nicht zum gleichen Ergebnis.
- Erkennt Natürliche Sprache des Nutzers nicht (Der Nutzer muss keine “Befehle” für die Kommunikation mit der Applikation lernen).

### Alternative Lösungsmöglichkeiten:

Wenn es zu dem Fall kommt, dass die Dialogflow Api nicht einwandfrei funktionieren sollte, wird alternativ Microsoft LUIS Language Understandig API betrachtet, um die Ziele des Projektes im vollen Umfang zu erfüllen. Eine letzte und unerwünschte Option ist eine komplette Abschaffung der sprachgesteuerten Funktionen in der Applikation .
 
## 2.3.---

## 2.4. ---



# Erfordernisse und Anforderungen (Use Case relevant)
 
## 1. Erfordernisse

+  Ein/e Nutzer/in muss unabhängig von seinen individuellen Fähigkeiten die Möglichkeit haben, mit dem System zu interagieren, um das Angebot der Artothek in Anspruch nehmen zu können

+  Ein/e Nutzer/in muss die Möglichkeit haben die Verfügbarkeit eines Werkes überprüfen können,  um eine Ausleihe/eine Reservierung tätigen zu können

+  Ein/e Nutzer/in muss die Möglichkeit haben ein Werk online reservieren zu können, um eine Fahrt/einen Anruf zur Artothek zu ersparen

+  Ein/e Nutzer/in muss über die Werke, die ihm/ihr möglichst gefallen könnten, informiert werden, um die Auswahl der Werkes angenehmer und leichter gestalten zu können

+ Ein/e Nutzer/in muss die vom System empfohlenen Werke zu favoriten hinzufügen können, um eine Ausleihe/eine Reservierung tätigen zu können



## 2. Anforderungen

 +  [A2] Ein/e Nutzer/in muss die Möglichkeit haben, Funktionen des Systems sprachgesteuert zu nutzen

+  [A15] Ein/e Nutzer/in muss am System eine Möglichkeit haben, ein Werk näher betrachten zu können

+  [A16] Ein/e Nutzer/in muss am System eine Möglichkeit haben, Beschreibung des Werkes lesen zu können

+  [A17] Ein/e Nutzer/in muss am System die Verfügbarkeit eines Werkes erkennen können

+  [A21] Ein/e Nutzer/in muss am System eine Möglichkeit haben, ein Werk zu Favoriten hinzufügen zu können

+  [A22] Ein/e Nutzer/in muss am System eine Möglichkeit haben, ein Werk aus Favoriten entfernen zu können

+  [A36] Ein/e Nutzer/in muss am System die Möglichkeit erkennen können, die empfohlenen Werke zu favoriten hinzufügen zu können


# (Iterierte) Modellierungen

## **1. Affinity Diagram**

## **2. Use Case**

## **3. Aktivitätsdiagramm**
![aktivitätsdiagramm_v01](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Aktivit%C3%A4tsdiagramm.drawio.png "Aktivitätsdiagramm V01")

## **4. Architecture Diagram V2**
![architekturdiagramm_v02](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Architecture%20Diagram_v2.png "Architekturdiagramm V02")

## **5. Entity-Relationship-Modell**
![erm](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-ERM.drawio.png "Entity-Relationship-Modell")

## **6. Paper Prototyp**
