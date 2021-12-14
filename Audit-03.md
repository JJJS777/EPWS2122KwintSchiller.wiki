# Fragestellung zum Audit 03

+ Weiterentwickelte Projektrisiken, Typen von Projektrisiken können beispielsweise sein:
+ Architekturell
+ Kommunikation / Interaktion von Anwendungsobjekten
+ Technisch
+ Kompetenzorientiert
+ Begründung der Auswahl der PoCs, dazu, wie gut sie die Projektrisiken abdecken und auch Feedback zu Code, Feedback zu Spezifikation der PoCs
Deliverables für den 3. Audit (Projektplan)





## 1. Risiken und PoCs iteration # 2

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

### **2.4. Technischen Risiken**

#### 2.4.1. Nutzung einer mobilen Anwendung unterwegs

Wenn der Nutzer dem System erlaubt mobile Daten zu nutzen kann eine Suche und der Werkauswahl einen hohen Datenvolumenverbrauch verursachen, um dies zu vermeiden sollen die Maßnahmen zur Regulierung der Datenvolumen ergriffen werden. 
Falls es zu dem Fall kommt, dass der Nutzer unterwegs das System mit mobilen Daten benutzt, sollen die Bilder der Werke nicht in einer hohen Auflösung angezeigt werden. 
Dafür müssen für jedes Werk Bilder mit unterschiedlichen Auflösung(hoch, niedrig) in der DB gespeichert werden und je nach der Verbindungsart des Clients ein passendes Werkbild zur Verfügung stellt.


#### 2.4.2. Internetausfall
Eine stabile Internetverbindung ist für erfolgreiche Nutzung des Systems vorausgesetzt, dennoch ist ein Ausfall der Internetverbindung, insbesondere unterwegs möglich. Um zu vermeiden, dass es zu einem negativen Erlebnis durch die Nutzung des Systems kommt, soll System die Favoriten, den den Letzten Suchverlauf & und x-Werke ensprechended des K-Nearest Neighbor (KNN) -Algorithmus cashen.


#### 2.4.3. Ein gleichzeitiger Zugriff auf ein Datenbankobjekt

Mehrere Nutzer versuchen eine Änderung an einem Datenbankobjekt durchzuführen. Dies führt zu Problemen und inkonsistenzen der Datenbestände. Ein solches Risiko kann durch die parallele Transaktionsverarbeitung verhindert werden, die ein gleichzeitiger Zugriff auf ein Datenbankobjekt blockiert.

#### 2.5. Potenzielle Risiken bei der Realisierung der Sprachsteuerung:
#### 2.4.4. Kommunikation mit Sprachsteuerungdienst
Um einen Zugang zu dem System für möglichst breites Publikum zu gewährleisten ist es eine Sprachsteuerung im System vorgesehen. Die Dialogflow API versteht eine natürliche Sprache und ermöglicht eine Speech-to-Text Umwandlung, sodass auch die Nutzer mit Behinderung das System bedienen können. Es ist durchaus möglich, dass der Nutzer einen unbekannten "Befehl" an das System abgibt, der von dem Dienst nicht erkannt wird oder das die "Befehle" nicht zu gewünschtem Ergebnis führen. 


#### 2.4.6. Komplikationen bei der Nutzung Speech to Text Anfragen in Web Applikation

Mobile Geräte verfügen über eine in das Betriebssystem integrierte Speech to Text Funktion. Damit wird die  Stimme des Nutzers auf dem Smartphone ausgewertet und als Text an einen Web Service weitergeleitet, der für die richtige Zuordnung der Sprachbefehle verantwortlich ist. 

Die Aufzeichnung der Stimme auf einem Rechner (in der Webapplikation) hat eine größere Datenmenge, die an den Web Service übertragen werden müssen als Folge.  Es wird keinen Text, sondern eine Aufzeichnung gesendet, die dann mithilfe des externen Dienstes in textuelle Form weiterverarbeitet wird.  

Dadurch kann noch einen zusätzlichen Aufwand bei der Speech to Text Umwandlung auf Dienstseite berechnet werden, was zu den höheren Kosten des externen Webdienstes führen kann. 


				


# 1. Erfordernisse / Anforderungen Sollen wir hier nur sauber definierte E/A schreiben, die Use Case relevant sind? und alle anderen in ein Dokument reinpacken
 
## 1.1. Erfordernisse

+ Ein*e Nutzer/in muss einfache Bedienungen für eine Kunstausleihe haben, um ein gewünschtes Werk unkompliziert ausleihen zu können


+ Ein*e Nutzer*in muss die Webseite der Artothek besuchen, um den Online Katalog (* im weiterem System) nutzen zu können


+ Ein*e Nutzer*in soll über ein mobiles/stationäres Gerät mit Internetzugang verfügen, um das System nutzen zu können


+ Ein*e Nutzer*in muss über ein mobiles/stationäres Gerät mit Internetzugang verfügen, um im System eine neue Suche durchführen zu können


+ Ein*e Nutzer*in muss die Möglichkeit haben ein System zu nutzen, um einen Vorauswahl zur nächsten Ausleihe treffen zu können


+ Ein*e Nutzer*in muss die Möglichkeit haben ein System auf mehreren Sprachen zu nutzen, um mit dem System Probleme effizient lösen zu können

+ Ein*e Nutzer*in muss unabhängig von seinen individuellen Fähigkeiten die Möglichkeit haben, mit dem System zu interagieren, um das Angebot der Artothek in Anspruch nehmen zu können


+ Ein*e Nutzer*in muss sich registrieren (können), um das System mit voller Funktionalität nutzen zu können

+ Ein*e Nutzer*in muss die Werke anhand verschiedener Werkeigenschaften (Autorenname, Titel. ect.) finden können, um einen Vorauswahl für die spätere Ausleihe treffen zu können


+ Ein*e Nutzer*in muss seine Suchvorgänge im System speichern können, um später auf die Suchhistorie zugreifen zu können

+ Ein*e Nutzer*in muss die Möglichkeit haben die Verfügbarkeit eines Werkes überprüfen können,  um eine Ausleihe/eine Reservierung tätigen zu können


+ Ein*e Nutzer*in muss die Möglichkeit haben ein Werk online reservieren zu können, um eine Fahrt/einen Anruf zur Artothek zu ersparen


+ Ein*e Nutzer*in muss die Möglichkeit haben Auskunft über die Kontaktinformationen der Artothek zu bekommen, um sich mit dieser in Verbindung zu setzen


+ Ein*e Nutzer*in muss über die Verantwortung für die sichere Aufbewahrung des Werkes aufgeklärt werden, um das Werk ordnungsgemäß zurückgeben zu können


+ Ein*e Nutzer*in muss die möglichkeit bekommen, sich an den Rückgabetermin erinnern zu lassen, um das ausgeliehene Werk rechtzeitig auf die Rückgabe vorbereiten zu können


+ Ein*e Nutzer*in muss über die Wiederverfügbarkeit des reservierten Werkes informiert werden, um das gewünschte Werk ausleihen zu können


+ Ein*e Nutzer*in muss über die Werke, die ihm/ihr möglichst gefallen könnten, informiert werden, um die Auswahl der Werkes angenehmer und leichter gestalten zu können
+ Ein*e Nutzer*in soll ein Werk mit anderen Personen teilen können, um sich mit anderen Nutzer*innen austauschen zu können


## 1.2. Anforderungen

 

+ Ein*e Nutzer*in muss am System die Möglichkeit erkennen, eine andere Sprache einstellen zu können


+ Ein*e Nutzer*in muss die Möglichkeit haben, Funktionen des Systems sprachgesteuert zu nutzen


+ Ein*e Nutzer*in muss am System eine Möglichkeit, sich zu registrieren, erkennen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit, sich anzumelden erkennen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit, sich abzumelden erkennen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit, sein Account zu löschen erkennen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit, ein Werk zu suchen erkennen zu können


+ Ein*e Nutzer*in muss am System den Ergebnis der Suche erkennen zu können


+ Ein*e Nutzer*in muss am System die Möglichkeit erkennen, den Ergebnis der Suche sortieren zu können


+ Ein*e Nutzer*in muss am System die Möglichkeit erkennen, die Suchhistorie speichern zu können


+ Ein*e Nutzer*in muss am System die Möglichkeit erkennen, die Suchhistorie abrufen zu können


+ Ein*e Nutzer*in muss am System die Möglichkeit erkennen, die Suchhistorie löschen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, nach Anfangsbuchstaben eines Künstlers suchen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben ein Werk, unter anderem nach folgenden Kriterien (Farben, Motive) zu suchen


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Werk näher betrachten zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, Beschreibung des Werkes lesen zu können
+ Ein*e Nutzer*in muss am System die Verfügbarkeit eines Werkes erkennen können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, über den Verleihvorgang informiert werden zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, die Kontaktinformationen der Artothek erkennen zu können 


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben Artothek zu kontaktieren


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Werk zu Favoriten hinzufügen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Werk aus Favoriten entfernen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Werk für seine spätere Ausleihe speichern zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Werk aus den Werken, die für die spätere Ausleihe vermerkt wurden, entfernen zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Werk reservieren zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein reserviertes Werk stornieren zu können


+ Ein*e Nutzer*in muss bei Reservierung eines Werkes am System erkennen können, wie man mit Werken umgehen soll


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben ein Werk reservieren zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, die Geeignetheit eines Werkes in eigenem Raum ausprobieren zu können 


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben ein Bild hochzuladen 
+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, den Maßstab eines Werkes verändern zu können


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Kunstwerk für die Ausleihe vorbestellen


+ Ein*e Nutzer*in muss vom System benachrichtigt werden, wann der nächste Rückgabetermin stattfindet


+ Ein*e Nutzer*in muss am System eine Möglichkeit haben, ein Kunstwerk für weitere Verlängerung vormerken zu können
+ Ein*e Nutzer*in muss vom System über die Wiederverfügbarkeit eines reservierten Werkes benachrichtigt werden


+ Ein*e Nutzer*in muss am System Empfehlungen zu seiner nächsten möglichen Ausleihe erkennen zu können


+ Ein*e Nutzer*in soll am System eine Möglichkeit erkennen, ein Werk mit anderen Personen teilen zu können



