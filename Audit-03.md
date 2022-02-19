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
+ [Nutzungskontext](#nutzungskontext)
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
 
## 2.3. (Bild-)Daten der Artothek
### Beschreibung
Um einen möglichst realitätsnahen vertikalen Prototyp bauen zu können, sind wir auf Daten der Artothek angewiesen. Wir möchten uns über eine API die Attribute, Bild und Metadaten der Werke der Artothek in unsere lokale Postgresql Base-Service-Datenbank ziehen, um mit diesen Daten zu arbeiten. Die JSON-Daten werden über GET gezogen, in das Format der Datenbanktabelle Artworks gebracht gespeichert. 

### Exit
Die Artothek hat eine Schnittstelle zur Ihrer Datenbank (API) worüber wir uns die Attribute, Bild und Metadaten der Werke ziehen können. Der Server der Artothek ist erreichbar und kann die GET-Anfrage verarbeiten und die gewünschten Daten ausliefern. Ein GET auf die Ressource Kunstwerk muss mindestens die Attribute (title, year, artist, objectName, classification, medium, dimensions, country, primaryImage) des Bildes liefern und eine visuelle repräsentation des Kunstwerkes. Die visuelle Repräsentation des Bildes wird in form einer URL in unserer Datenbank gespeichert. Das Frontend Fetcht sich das Bild wenn es angezeigt werden soll. Der Lokale Datenbank-Server ist in betrieb und kann die gelieferten Daten in die Tabelle Artworks speichern. Die Daten stehen nun zur weiteren verarbeitung lokal bereit. Andere Service Komponenten können sich die Daten mithilfe von SQL Queries aus der Datenbank holen, diese verändern, aktualisieren und erneut speichern.

### Fail
Die Artothek bzw. Kulturelles Erbe hat keine API zur Verfügung.

### Alternativer Flow
Die Artothek stellt uns einen Datenbank export zur Verfügung

### Fail
Der Export hat kein kompatibles Format 
Es dauert zu lange die Daten in unsere Prototyp-Datenbank einzupflegen
Es steht keine visuelle Repräsentation des Kunstwerks zur Verfügung

### Fallback
Wir nutzen als Dummy-Daten die Daten, die von der API des MET Museums  zur verfügung gestellt werden. Über die Schnittstelle können wir uns Kunstwerke mit deren Attributen und einer visuellen repräsentation ziehen. Der Server des MET Museums ist erreichbar und kann die GET-Anfrage verarbeiten und die gewünschten Daten ausliefern. Ein GET auf die Ressource Kunstwerk muss mindestens die Attribute (title, year, artist, objectName, classification, medium, dimensions, country, primaryImage) des Bildes liefern und eine visuelle repräsentation des Kunstwerkes. Die visuelle Repräsentation des Bildes wird in form einer URL in unserer Datenbank gespeichert. Das Frontend Fetcht sich das Bild wenn es angezeigt werden soll. Der Lokale Datenbank-Server ist in betrieb und kann die gelieferten Daten in die Tabelle Artworks speichern. Die Daten stehen nun zur weiteren verarbeitung lokal bereit. Andere Service Komponenten können sich die Daten mithilfe von SQL Queries aus der Datenbank holen, diese verändern, aktualisieren und erneut speichern.

### Fail
die Werke der MET API haben andere Attribute, wie die Werke unseres Referenzbeispiels
Es steht nicht zu jedem Bild eine visuelle repräsentation zur Verfügung
Die API der MET stellt keine oder nur unzureichend Metadaten zu den Kunstwerken zur Verfügung
Die Anfragen an die MET API liefern 400er oder 500er statuscodes 



## 2.4. Anwendungslogik
### Beschreibung:
dem Nutzer / der Nutzerin soll durch die AL, mit Hilfe eines RE, Bilder präsentiert werden die dem Nutzer / der Nutzerin mit hoher wahrscheinlichkeit gefallen. Der Nutzerin soll es dann möglich sein, diese Bilder auf dem Dashboard zu durchsuchen. Wird ein Werk von interesse gefunden, soll es der Nutzerin möglich sein das Werk zu favorisieren, mit dem Werk zu interagieren, das Werk zu reservieren oder sich eine Benachrichtigung über die Verfügbarkeit des Werkes einzurichten. 
Spezifikation
Der RE wird im Microservice “recommendation-service” Implementiert. Dieser MS verfügt über eine eigene Datenbank - “db_recommendation”. In der Datenbank wird die Favoriten-Historie für die einzelnen Benutzer, d.h. das hinzufügen und entfernen von Favoriten und die daraus resultierenden Empfehlungen gespeichert. 

Fügt eine Userin eine neues Bild zu ihren Favoriten hinzu (POST auf Favorites), wird ein Event über eine Message Queue an den Recommendation-Service gesendet. Das Event der MSQ besteht aus UserID, dem Artwork und der Aktion, also Hinzufügen oder entfernen eines Bildes.

Der Algorithmus des RE basiert auf dem [Jaccard-Koeffizient][1]. Der Jaccard-Koeffizient wird zur Berechnung der Ähnlichkeit zwischen Personen anhand ihrer Favoriten-Historie verwendet. Der RS speichert für jeden User die Werke, die Ihm / Ihr gefallen könnten. Das Dashboards, das die empfehlungen visualisieren soll, zieht sich die entsprechenden Daten vom RS (GET auf Recommendations) 

### Exit:
Eine Userin fügt eine Artwork zu ihren Favoriten hinzu (POST …). Im Base Service wird ein neuer DB Eintrag in der Tabelle Favorites mit der User-ID und der Artwork-ID erstellt. Gleichzeitig wird ein neues Event in die MSQ gelegt. 

Der Recommendation-Service holt sich das Event aus der MSQ und erstellt einen neuen DB Eintrag unter der jeweiligen Benutzer-Historie (User-ID, Aktion, Artwork-ID) und der Recommendation Engine Algorithmus errechnet auf Basis des Events neue Empfehlungen. Das neue Empfohlene Artwork wird für den jeweiligen Benutzer in die DB geschrieben und an das Frontend ausgespielt. 

Es werden passende Werke auf dem Dashboard angezeigt. Die interaktion mit den Werken funktioniert. Es gibt hinreichende viele Nutzer*innen, Artworks und Historien, damit der RE passende Empfehlungen generieren kann.  

### Fail:
Es gibt nicht genug Benutzer*innen um Empfehlungen zu generieren
Es gibt nicht genug Artworks um Empfehlungen zu generieren
Es gibt nicht genug User*innen die bereits Bilder als Favo. gespeichert haben um Empfehlungen zu generieren

### Fallback: 
Es wird keine AL implementiert und der Nutzerin stehen nur die basis i/o funktionen zur verfügung


# **Nutzungskontext**

+ **Benutzer:**
  + Der vertikaler Prototyp wird mit Fokus auf die Nutzergruppe:
    + der Nutzer, die bereits mit dem Angebot der Artothek vertraut sind
    + einen aktiven Account bei der AT haben
    + und ein mobiles Endgerät nutzen 
modelliert und Implementiert.

+ **Arbeitsaufgaben:** 
  + s. relevante [Use Cases](#2-use-case)
  + Werke suchen
  + Werk zu favoriten speichern
  + Werke suchen & finden, das gerne ausgeliehen werden möchte
  + Werk Reservieren

+ **Arbeitsmittel:**
  + Software: native mobile Applikation
  + Hardware: mobiles Endgerät

+ **physische Umgebung:**
  + unterwegs, mit öffentlichen Verkehrsmitteln
  + Soziale Umgebung: nicht näher definiert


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
![Affinity Diagram](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Affinity_Diagramm_Artothek_v02.jpg "Affinity Diagramm")

## **2. Use Case**
![use case](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Use_Case.png "Use Case")

## **3. Aktivitätsdiagramm**
![aktivitätsdiagramm_v01](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Aktivit%C3%A4tsdiagramm.drawio.png "Aktivitätsdiagramm V01")

## **4. Architecture Diagram V2**
![architekturdiagramm_v02](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Architecture%20Diagram_v2.png "Architekturdiagramm V02")

## **5. Entity-Relationship-Modell**
![erm](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-ERM.drawio.png "Entity-Relationship-Modell")

## **6. Paper Prototyp Variante 1**

![PP](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Paper_Prototyp(Frontend_skizze_V1_Menü_seitlich).jpg "Paper Prototyp1")
## **7. Paper Prototyp Variante 2**

![PP](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Paper%20Prototyp(Frontend_V2_Menü_funktionen_unterleiste).jpg "Paper Prototyp2")

[1]:https://maori.geek.nz/gers-anatomy-how-to-generate-good-enough-recommendations-2ad21ed58f6f
