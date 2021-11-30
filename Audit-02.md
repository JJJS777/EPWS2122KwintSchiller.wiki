# Fragestellung zum Audit 02

+ Weiterentwickelte Projektrisiken, Typen von Projektrisiken können beispielsweise sein:
+ Architekturell
+ Kommunikation / Interaktion von Anwendungsobjekten
+ Technisch
+ Kompetenzorientiert
+ Begründung der Auswahl der PoCs, dazu, wie gut sie die Projektrisiken abdecken und auch Feedback zu Code, Feedback zu Spezifikation der PoCs
Deliverables für den 3. Audit (Projektplan)

# 1. Erste Erfordernisse / Anforderungen
 
## 1.1. Erfordernisse
		 	 	 		
+ „Der Nutzer muss einfache Bediengungen für eine Kunstausleihe haben, um ein gewünschtes Werk unkompliziert ausleihen zu können“ 			
+ „Der Nutzer muss die Möglichkeit haben die Website und Online-Katalog zu nutzen, um einen Vorauswahl zur nächsten Ausleihe treffen zu können“ 				
+ „Der Online-Katalog muss regelmäßig (alle 5-10 Minuten) aktualisiert werden, um immer einen aktuellen Ausleihstatus des Werkes abrufen zu können“ 
 
 			
## 1.2. Anforderungen	
		
+ “Der Nutzer muss am System eine Möglichkeit haben, nach Anfangsbuchstaben eines Künstlers suchen zu können”
+ “Der Nutzer muss am System eine Möglichkeit haben, eine Suche fehlerfrei durchführen zu können”
+ “Der Nutzer muss am System eine Möglichkeit haben ein Werk, unter anderem nach folgenden Kriterien (Farben, Motive) zu suchen”
+ “Der Nutzer muss am System eine Möglichkeit haben ein Werk reservieren zu können”
+ “Der Nutzer muss am System eine Möglichkeit haben, die Geeignetheit eines Werkes in eigenem Raum ausprobieren zu können ”
+ “Der Nutzer muss am System eine Möglichkeit haben ein Bild hochzuladen ”
+ “Der Nutzer muss am System eine Möglichkeit haben, den Maßstab eines Werkes verändern zu können ”
+ “Der Nutzer muss am System eine Möglichkeit haben, den Maßstab eines Werkes verändern zu können ”
+ “Der Nutzer muss am System eine Möglichkeit haben, ein Kunstwerk für die Ausleihe vorbestellen”



## 2. Risiken und PoCs

### **2.1. Risiken in der Projektdurchführung**

#### 2.1.1. Keine Erfahrung mit dem Vorgehen Rapid Contextual Design

Das gewählte Vorgehensmodell RCD basiert auf dem Vorgehensmodell Contextual Design und hat das Ziel den Benutzer so früh wie möglich in Designprozess zu involvieren und gleichzeitig bestehende gewöhnliche Organisationsmethoden und Abläufe zu behalten. Eine Zentrale Rolle bei der Durchführung dieses Vorgehensmodells spielen Contextual Inquiries und Interpretation der Interview, Erstellung von Affinitätsdiagrammen, Paper-Prototypes und Mockup Design und deren Tests. 

Da das gewählte Vorgehensmodell und die benutzten Methoden zum Teil für die Teammitglieder neu sind, werden zusätzliche Ressourcen für die Auseinandersetzung mit den Techniken des RCD geplant. 

#### 2.1.2. Erstellung eines Affinity Diagrams

Aufgrund der vorgegeben Team Größe von zwei Personen ist es uns nicht möglich ein qualitativ Hochwertiges AD zu erarbeiten. Nach unserem Vorgehensmodell [Rapid Contextual Design - Lightning Fast][1] sind mindestens 4 Personen erforderlich. Hier entsteht das Risiko, dass potentiale unerkannt bleiben. Sollte das Interesse an dem Projekt steigen muss u.a. dieser Schritt integriert werden.

#### 2.1.3. keine Erfahrung mit Implementierung der interaktiven Systeme für Menschen mit Behinderung_

Einer der Fokuspunkten des zukünftigen Systems ist die Implementierung einer Funktion, die den Menschen mit Behinderung einen Zugang zum Angebot zu der Kölner Artothek ermöglicht. 
Eine solche implementierung erfordert spezielles Wissen/Erfahrung in dem Bereich, was zu dem Zeitpunkt der Projektplanung nicht vorhanden ist. 
Um die geplante Funktionen umzusetzen, werden die Ressourcen um die tiefere Einarbeitung in die Algorithmen, Techniken und bestehende Bibliotheken vorgesehen. 
 
#### 2.1.4. das Ausfallen einer der Teammitglieder

Eine durchgehende Leistung beider Teammitglieder spielt bei einer Teamgröße von zwei Personen eine sehr große Rolle. Falls ein Teammitglied nicht in der Lage ist, für einen bestimmten Zeitraum seine/ihre Aufgabe durchzuführen, besteht ein großes Risiko, dass das ganze Projekt scheitert und das der Projektplan nicht eingehaltet werden kann.

Um dieses Risiko zu minimieren, wird es vorgesehen, einige Methoden aus dem Vorgehensmodell zu entfernen (wie Beispielsweise: die Anzahl an Interviews/Tests zu verringern), um den Aufwand zu reduzieren und trotzdem zu dem Projektende eine gute Leistung zu bringen.  

### **2.2. Risiken aus der Domäne**

Eine erfolgreiche Durchführung des Projektes hängt unter anderem von der Kommunikation des Teams mit dem wichtigen Stakeholder - Artothek. Die Information, die das Team aus den Treffen mit der Artothek gewinnt, sind sehr wertvoll. Andere Quellen können diesen Informationsgewinn nur hinreichend ersetzen. Ein nicht zu unterschätzendes Risiko ist daher das Scheitert der Kooperation und kommunikation mit der Artothek 

### **2.3. Architekturellen Risiken**

#### 2.3.1. Kommunikation mit Datenbank

Eine erfolgreiche Nutzung des Systems ist nur dann möglich, wenn eine Datenbank-Instanz erreichbar ist. Wenn dies nicht der Fall ist,  besteht die Gefahr, dass es zum kompletten Verzicht der Systemnutzung führt.

**Exit Kriterium:** Mit Hilfe einer Micro-Services Architektur und Redundanter Datenbanken-Instanzen Ausfälle und Überlastung minimieren

**Fail Kriterium:** Es besteht keine Verbindung zur DB-Instanz, der Connection Pool ist Überlastet oder die DB-Instanz ist Down
 
**Fallback Kriterium:** Der Benutzer wird über das Problem informiert und bekommt ein Fallback-Image angezeigt

### **2.4. Technischen Risiken**

#### 2.4.1. Nutzung einer mobilen Anwendung unterwegs

Wenn der Nutzer dem System erlaubt mobile Daten zu nutzen kann eine Suche und der Werkauswahl einen hohen Datenvolumenverbrauch verursachen, um dies zu vermeiden sollen die Maßnahmen zur Regulierung der Datenvolumen ergriffen werden. 
Die Exit und Fail Kriterien sind in diesem Fall überflüssig, da es kein Fail Kriterium wäre, dass der Nutzer dem System erlaubt die mobile Daten zu nutzen.

**Fallback Kriterium:** Falls es zu dem Fall kommt, dass der Nutzer unterwegs das System mit mobilen Daten benutzt, sollen die Bilder der Werke nicht in einer hohen Auflösung angezeigt werden. 
Dafür müssen für jedes Werk Bilder mit unterschiedlichen Auflösung(hoch, niedrig) in der DB gespeichert werden und je nach der Verbindungsart des Clients ein passendes Werkbild zur Verfügung stellt.


#### 2.4.2. Internetausfall
Eine stabile Internetverbindung ist für erfolgreiche Nutzung des Systems vorausgesetzt, dennoch ist ein Ausfall der Internetverbindung, insbesondere unterwegs möglich.   

**Exit Kriterium:** Eine Internetverbindung besteht, das System Cacht die Favoriten, den den Letzten Suchverlauf & und x-Werke ensprechended des K-Nearest Neighbor (KNN) -Algorithmus 

**Fail Kriterium:** Es besteht keine Internetverbindung, Spracherkennung funktioniert nicht, der Zugriff auf die DB-Instanz funktioniert nicht nur Lokal gespeicherte Daten können ausgespielt werden.

**Fallback Kriterium:** Das System setzt den Nutzer in Kenntnis über die fehlenden Internetverbindung. 
Das System informiert den Nutzer (einmalig) welche Funktionalität in diesem Fall noch zur verfügung steht. 
Das System spielt die Clientseitig gecachten Daten entsprechend der Anfragen aus.


#### 2.4.3. Ein gleichzeitiger Zugriff auf ein Datenbankobjekt

Mehrere Nutzer versuchen eine Änderung an einem Datenbankobjekt durchzuführen. Dies führt zu Problemen und inkonsistenzen der Datenbestände.

**Exit Kriterium:** Ein Nutzer reserviert ein Werk
**Fail Kriterium:** Mehrere Nutzer versuchen gleiches Werk zu reservieren
**Fallback Kriterium:** Eine parallele Transaktionsverarbeitung verhindert ein gleichzeitiger Zugriff auf ein Datenbankobjekt. 

#### Potenzielle Risiken bei der realisierung der Sprachsteuerung:
#### 2.4.4. Kommunikation mit Sprachsteuerungdienst
Um einen Zugang zu dem System für möglichst breites Publikum zu gewährleisten ist es eine Sprachsteuerung im System vorgesehen. Die Dialogflow API versteht eine natürliche Sprache und ermöglicht eine Speech-to-Text Umwandlung, sodass auch die Nutzer mit Behinderung das System bedienen können.  

**Exit Kriterium:** die von dem Nutzer gesendete Sprachnachricht wird korrekt erfasst und führt zu der Ausführung einer gewünschten Funktion im System.

**Fail Kriterium:** es ist durchaus möglich, dass der Nutzer einen unbekannten Befehl an das System abgibt, der von dem Dienst nicht erkannt wird. 

**Fallback Kriterium:** Der Nutzer wird von dem System informiert, dass der Befehl nicht korrekt ausgeführt wurde und bekommt ggf. einen Befehlvorschlag. 

#### 2.4.5. Begrenzte Anzahl an Speech to Text Anfragen an mobilen Geräten

Betriebssysteme Android und IoS limitieren  die Anzahl der  Sprachanfragen. 
Bei IoS Geräten werden nicht mehr als [Tausend Anfragen pro Stunde erlaubt][3].
*Die Information über Limitierung der Android Geräten ist nicht verfügbar.

**Exit Kriterium:** Benutzer sendet nicht mehr als 1000 sprachlichen Anfragen pro Stunde  an das System.

**Fail Kriterium:** Die Anzahl möglicher Anfragen wird überschritten.
 
**Fallback Kriterium:** Der Benutzer wird über die Überschreitung der Anfragengrenze und über die gebliebene Wartezeit ,bis eine neue Sprachanfrage gesendet werden kann,  informiert.

#### 2.4.6. Komplikationen bei der Nutzung Speech to Text Anfragen in Web Applikation

Mobile Geräte verfügen über eine in das Betriebssystem integrierte Speech to Text Funktion. Damit wird die  Stimme des Nutzers auf dem Smartphone ausgewertet und als Text an einen Web Service weitergeleitet, der für die richtige Zuordnung der Sprachbefehle verantwortlich ist. 

Die Aufzeichnung der Stimme auf einem Rechner (in der Webapplikation) hat eine größere Datenmenge, die an den Web Service übertragen werden müssen als Folge.  Es wird keinen Text, sondern eine Aufzeichnung gesendet, die dann mithilfe des externen Dienstes in textuelle Form weiterverarbeitet wird.  

Dadurch kann noch einen zusätzlichen Aufwand bei der Speech to Text Umwandlung auf Dienstseite berechnet werden, was zu den höheren Kosten des externen Webdienstes führen kann. 

#### 2.4.7. Zu den anderen Risiken in dieser Kategorie gehören:

- der Nutzer muss über ein Mikrofon verfügen und eine Berechtigung der Mikrofonsnutzung abgeben.
- Unter anderem erfolgt eine Übertragung der sensiblen Daten (Aufzeichnung der Stimme des Benutzers), worüber der Nutzer informiert werden soll und als vertrauensschädigend auf die Beziehung zwischen System und Benutzer auswirken kann. 
				
+ [Experimentelle API][2]


## 3. Statistische Daten der aktiven Nutzer der Arthotek (2019)

Insgesamt: 

<table>
  <tr>
   <td>
    <strong>Bezeichnung</strong>
   </td>
   <td>
    <strong>Anzahl</strong>
   </td>
   <td>
    <strong>Anzahl in %</strong>
   </td>
  </tr>
  <tr>
   <td>
14- 19 Jahre   </td>
   <td>
   57
   </td>
   <td>
   17,48%
   </td>
  </tr>
 <tr>
   <td>
20- 35 Jahre   </td>
   <td>
   46
   </td>
   <td>
14,11%
   </td>
  </tr>
 <tr>
   <td>
36-44 jahre		
  </td>
   <td>
   39
   </td>
   <td>
11,96%   </td>
  </tr>
 <tr>
   <td>
45-49 jahre		
  </td>
   <td>
26   </td>
   <td>
7,97%
   </td>
  </tr>
<tr>
   <td>
50-60 jahre	
  </td>
   <td>
84   </td>
   <td>
25,70%
   </td>
  </tr>
<tr>
   <td>
61-81 jahre
  </td>
   <td>
74   </td>
   <td>
	22,69%
   </td>
  </tr>
 <tr>
   <td>
    <strong>Insgesamt</strong>
   </td>
   <td>
    <strong>326</strong>
   </td>
   <td>
    <strong>100%</strong>
   </td>
  </tr>
</table>
Fazit: Anhand von oben genannten Zahlen ist es deutlich erkennbar, dass fast die Hälfte der Nutzer (49%) sind im  Alter 50 -80 Jahre. Anhand dessen kann man zum Schluss kommen, dass das Angebot der Artothek aus irgendeinem Grund nicht sehr attraktiv für jungere Generationen ist.

 
 # 4. Architektur des Systems
![architekturdiagramm_v01](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Architecture%20Diagram.drawio.png "Architekturdiagramm V01")

 # 5. Aktivitätsdiagramm
![aktivitätsdiagramm_v01](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Aktivit%C3%A4tsdiagramm.drawio.png "Aktivitätsdiagramm V01")

# 6. Affinity Diagramm erarbeiten
Im Affinity Diagramm werden die Probleme und Erkenntnisse über alle Kunden hinweg zusammengefasst.

## 6.1. Affinity Notes
Die Affinity Notes ergaben sich aus der Interpretation und Analyse der Contextual Inquiries.
![Affinity_Notes](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Affinity%20Notes.jpg "Affinity Notes")

## 6.2. Affinity Diagramm V01
Auf Basis der Affinity Notes wurde ein Affinity Diagramm erarbeitet. Hier liegt das AD in Version 1 vor und ist zZ noch unvollständig.
![Affinity_Diagramm_V01](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Affinity%20Diagramm%20Artothek.jpg "Affinity Diagramm V01")

 
 
 
[1]:https://www.elsevier.com/books/rapid-contextual-design/holtzblatt/978-0-12-354051-5
[2]:https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition
[3]:https://developer.apple.com/library/archive/qa/qa1951/_index.html#//apple_ref/doc/uid/DTS40017662


