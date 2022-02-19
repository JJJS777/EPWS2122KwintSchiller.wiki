# Fragestellung zum Audit 04



# Inhalt
+ [Funktionaler Prototyp](#funktionaler-prototyp)
+ [Evaluation des Prototyp](#evaluation-des-Prototyp)
+ [Wissenschaftliches Poster](#wissenschaftliches-poster)
+ [Integrierte Diagramme, Methoden und Modelle](#integrierte-diagramme--Methoden-und-modelle)
+ [Prozessassessment und Fazit](#prozessassessment-und-fazit)


# **Funktionaler Prototyp**

![FP](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Zusammenfassung%20Screenshots.png "Funktionaler Prototyp")

 Unter folgendem Link ist ein kurzes Video zum Prototyp: https://th-koeln.sciebo.de/s/fSkNEGCHSypv99S \
_Passwort:_ 1722


# **Evaluation des Prototyp**
## **Evaluationsplan**


**Evaluationsdesign**

_Testobjekt:_ funktionsfähiger Prototyp der mobilen Applikation der Artothek		

_Methodik:_  Retrospective Think Aloud	
	
_Zweck:_ Effektivität und Effizienz der Aufgabenerledigung prüfen, Benutzbarkeit und Benutzerfreundlichkeit des Systems testen, Probleme bei der Nutzung des Systems entdecken	
					
_Moderator/ Beobachter:_ Julian Schiller, Liana Kwint, Studenten der TH Köln

_Zeit der Sitzung:_ 30 Minuten für den Test 

_Auswertungstechniken:_ Deskriptive Statistik (quantitativ),  Methode der Erörterung (qualitativ) 

**Untersuchungsbedingungen**

Die Studie wird innerhalb eines Tages hybrid (online und live) durchgeführt : 
die Probanden und der Moderator befinden sich in einem Raum, der Moderator steuert die Testdurchführung über eine Online-Videokonferenz.
Für die Studie wurden zwei Probanden ausgesucht.

**Information zu Testpersonen**

![EE](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/%20Tabelle%201.%20Information%20zu%20den%20Testpersonen.png "Testpersonen") 

**Beschreibung der Testumgebung** 

Die Untersuchung wird in einem separaten Raum durchgeführt. Auf einem Notebook Macbook Pro wird einen Xcode Simulator Simulator installiert, der eine direkte Interaktion mit dem funktionsfähigen Prototyp der mobilen Applikation Artothek ermöglicht. 
Die Probanden bekommen einen Zugang zu dem Prototyp und eine Aufgabe. Die Aufzeichnung des Bildschirmes läuft parallel zu der Aufzeichnung der Person während des Tests über eine Zoom Session. Bei der Aufzeichnung wird das Verhalten der Probanden mit dem System durch Mausklicks und- Bewegungen, Emotionen und Gesichtsausdrücke und Kommentaren aufgenommen.
Die Testabläufe werden durch einen sich vor Ort befindenden Usability Spezialisten beobachtet und aus einer Perspektive aufgezeichnet: mittels einer eingebauten in dem Rechner des Probandes Kamera und Mikrofons. 
Der Moderator kann (falls nötig) die Anweisungen im Videokonferenz über das Mikrofon geben. Der Moderator selbst taucht in der Aufzeichnung nicht auf.  
Die Testpersonen bekamen vor der Durchführung der Videokonferenz eine Einverständniserklärung zu dem Video und Audioaufnahme (siehe Anhang). 						

**Durchführung**

Bevor es zur durchführung der Aufgabe kommt, wird von dem Moderator eine kurze Einführung gemacht in der das Konzept der Artothek vorgestellt. Unter anderem werden die Teilnehmer über eine Videoaufzeichnung aufgeklärt. 
Alle Probanden werden gebeten folgende Aufgaben zu erledigen: 

- die Suchleiste, um ein Kunstwerk zu suchen, finden,
- eine Favoritenliste finden, 
- die Empfehlungen finden, 
- ein Kunstwerk aus den Empfehlungen auswählen und untersuchen,
- ein Kunstwerk zu seiner/ihrer Favoritenliste hinzufügen, 
- ein Kunstwerk reservieren

Direkt im Anschluss wird jedem Proband eine Videoaufzeichnung(mit einer reduzierten Wiedergabegeschwindigkeit) präsentiert und folgende Weisung gegeben: 
“Bitte erzählen Sie ihre Gedanken bei der Durchführung der Aufgaben , wenn sie Sie sogar etwas unsinnig erscheinen. Es hilft uns sehr wenn sie viel erzählen”. 
Die Probanden, die zu lange an einer Stelle schweigen, werden von dem Moderator dazu aufgefordert ihre Gedanken zu äußern.

Außer Aussagen der Probanden, die sogenannte “qualitative Daten”, werden es folgende Variablen zur Messung der quantitativen Daten ausgewählt: 

![image](https://user-images.githubusercontent.com/32879742/154682703-96e4008e-337f-4053-8058-4972ff1b5bb6.png)


## **Auswertung der quantitativen Daten**
![EE](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Evaluation_Ergebnisse.png "Quantitative Daten")

## **Evaluationsergebnisse**

Insgesamt wurden keine Komplikationen beim Erledigen der Aufgaben festgestellt. Beide Probanden hatten ihre Ziele bei der AUfgabenerledigung mit dem System fehlerfrei, schnell und somit erfolgreich erreicht (sieh Tabelle 1. Taskperformance und Fehlerquote). 
Die Strukturierung des Layouts und Platzierung der Interaktions-Objekten fanden die Probanden angemessen. Die Interaktions-Objekte wurden im Interface durch geeignete Metaphern dargestellt, welche die mentale Modelle den Probanden gut unterstützten. 

**Gefundene Probleme**
	
Die meisten Probleme, die beim Usability-Test entdeckt wurden, sind bei den Probanden nicht bei der Durchführung der RTA verbalisiert worden (sieh Tabelle 2. Anzahl der erkannten Probleme pro Teilnehmer mit der RTA). Im Anschluss der TA Methode wurden den Probanden noch über konkrete Interaktionselemente / Aktionen Fragen gestellt, wobei folgende Probleme identifiziert wurden:

**Layout**
 
Im Bereich Layout hat einer der Probanden das Icon “Teilen” anders interpretiert. Laut DIN EN ISO 9241-110 Norm liegt hier ein Verstoß gegen Selbstbeschreibungsfähigkeit. 
Bei der Aufgabe “Kunstwerk zu ihrer Favoritenliste hinzufügen” hat einem der Probanden die Möglichkeit gefehlt, aus der Favoritenliste des Nutzers zu dem bereits ausgewählten Kunstwerk zurückzukehren. Gemäß DIN EN ISO 9241-110 Norm wird hier Steuerbarkeit und Erwartungskonformität verletzt: ein “Zurück” Symbol ist nicht vorhanden, der Nutzer kann nicht zum letzten Dialog zurückzukehren. 
Detaillierte Ansicht eines Kunstwerkes hat neben einem “Reservieren” Button noch ein Mikrofon Icon, welches den Proband irritiert hat. Der Proband konnte nicht nachvollziehen wofür die Sprachsteuerung Funktion in diesem Fenster benutzt werden soll  (DIN ES ISO 9241-110 Verletzung der  Erwartungskonformität). 	

**Terminologie**

Der Begriff “Kunstwerkname eingeben” in der Suchleiste der App Startseite war für einen Proband irreführend. Der Proband wurde deswegen “gezwungen” eine alternative zu der Suchleiste zu finden.   
Grund: Der Hinweis “Kunstwerkname eingeben” suggeriert dem Nutzer, dass er nur nach Kunstwerk Namen suchen darf, was nicht der Fall ist. Zusätzlich kann es vorkommen, dass Nutzer keine Information bezüglich der Titel des Kunstwerkes verfügen. Wenn es diesbezüglich keine Änderungen vorgenommen werden, könnte es für mehrere Nutzer zu dem kompletten Abbruch bei der ersten Nutzung des Systems führen. 


**Zusammenfassung**

Insgesamt waren die Ergebnisse der Evaluation sehr positiv. Keiner der Testpersonen fanden das System unnötig komplex und haben sich bei der Nutzung des Systems sehr sicher gefühlt.
Es wurden einige wenige Schwachstellen des Systems im Bereich Layout, Terminologie und Navigation entdeckt. 

**Verbesserungspotentiale**

* Tooltips hinzufügen, um Selbstbeschreibungsfähigkeit der Systemelementen zu erhöhen,
* die Möglichkeit zu dem vorherigen Dialog zurückzukehren hinzufügen, um die Steuerbarkeit zu gewährleisten, 
* die Begriffe in der Suchleiste so anpassen, dass der Nutzer mit dem Begriff von dem System unterstützt wird. 

# **Wissenschaftliches Poster**
![Wissenschaftliches Poster](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/EP_Plakat_final.jpg "QWissenschaftliches Poster")



# **Integrierte Diagramme, Methoden und Modelle**

## **Erfordernisse und Anforderungen Iteration 3**
+ [A1] Das System muss dem/der Nutzer/in die Möglichkeit bieten, eine andere Sprache einstellen zu können
+  [A2] Das System muss dem/der Nutzer/in die Möglichkeit bieten, Funktionen des Systems sprachgesteuert zu nutzen
+  [A3] Das System muss dem/der Nutzer/in die Möglichkeit bieten, sich im System registrieren zu können
+ [A4] Das System muss dem/der Nutzer/in die Möglichkeit bieten, sich im System anmelden zu können
+  [A5] Das System muss dem/der Nutzer/in die Möglichkeit bieten, sich von dem System abmelden zu können
+  [A6] Das System muss dem/der Nutzer/in die Möglichkeit bieten, sein persönlichen Account löschen zu können
+  [A7] Das System muss dem/der Nutzer/in die Möglichkeit bieten,  nach einem Kunstwerk suchen zu können
+  [A8] Das System muss dem/der Nutzer/in die Möglichkeit bieten, das Ergebnis der Suche erkennen zu können
+  [A9] Das System muss dem/der Nutzer/in die Möglichkeit bieten, das Ergebnis der Suche sortieren zu können
+  [A10] Das System muss dem/der Nutzer/in die Möglichkeit bieten, die Suchhistorie speichern zu können
+  [A11] Das System muss dem/der Nutzer/in die Möglichkeit bieten, die Suchhistorie abrufen zu können
+  [A12] Das System muss dem/der Nutzer/in die Möglichkeit bieten, die Suchhistorie löschen zu können
+  [A13] Das System muss dem/der Nutzer/in die Möglichkeit bieten, nach Anfangsbuchstaben eines Künstlers suchen zu können
+  [A14] Das System muss dem/der Nutzer/in die Möglichkeit bieten, nach Kriterien suchen zu können
+  [A15] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk näher betrachten zu können
+  [A16] Das System muss dem/der Nutzer/in die Möglichkeit bieten, Beschreibung des Kunstwerkes lesen zu können
+  [A17] Das System muss dem/der Nutzer/in die Möglichkeit bieten, die Verfügbarkeit eines Kunstwerkes erkennen zu können
+  [A18] Das System muss dem/der Nutzer/in die Möglichkeit bieten, über den Verleihvorgang informiert werden zu können
+  [A19] Das System muss dem/der Nutzer/in die Möglichkeit bieten, Kontaktinformationen der Artothek erkennen zu können 
+  [A20] Das System muss dem/der Nutzer/in die Möglichkeit bieten, Artothek kontaktieren zu können
+  [A21] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk zu seinen/ihren Favoriten hinzufügen zu können
+  [A22] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk aus seinen/ihren Favoriten entfernen zu können
+  [A23]  Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk für seine spätere Ausleihe speichern zu können
+  [A24] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk aus den Kunstwerken, die für die spätere Ausleihe vermerkt wurden, entfernen zu können
+  [A25] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk reservieren zu können
+  [A26] Das System muss dem/der Nutzer/in die Möglichkeit bieten, die Reservierung eines Kunstwerks stornieren zu können
+  [A27] Falls ein/e Nutzer/in ein Kunstwerk reservieren möchte, muss das System dem/der Nutzer/in die Möglichkeit bieten, die Information über den korrekten Umgang mit einem Kunstwerk erkennen zu können
+  [A28] Das System muss dem/der Nutzer/in die Möglichkeit bieten,  die Geeignetheit eines Kunstwerkes in eigenem Raum online ausprobieren zu können 
+  [A29] Das System muss dem/der Nutzer/in die Möglichkeit bieten ein Bild hochzuladen 
+  [A30] Das System muss dem/der Nutzer/in die Möglichkeit bieten, den Maßstab eines Kunstwerkes verändern zu können
+  [A31] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk für die Ausleihe vorbestellen zu können
+  [A32] Das System muss fähig sein, den/die Nutzer/in  über den nächsten Rückgabetermin zu benachrichtigen
+  [A33] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk für weitere Verlängerung vormerken zu können
+  [A34] Das System muss fähig sein den/die Nutzer/in über die Wiederverfügbarkeit eines reservierten Kunstwerkes zu benachrichtigen
+  [A35] Das System muss dem/der Nutzer/in die Möglichkeit bieten, Empfehlungen zu seiner/ihrer nächsten möglichen Ausleihe erkennen zu können
+ [A36] Das System muss dem/der Nutzer/in die Möglichkeit bieten, die empfohlenen Kunstwerke zu favoriten hinzufügen zu können
+  [A37] Das System muss dem/der Nutzer/in die Möglichkeit bieten, ein Kunstwerk mit anderen Personen teilen zu können


## **Affinity Diagramm Iteration**

![AD2](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Affinity_Diagramm_Artothek_v03.jpg "Affinity Diagramm v2")

## **Projektplan Iteration**

![PP2](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Projektplan_Artothek%2010.02.2022.png "Projektplan v2")

# **Prozessassessment und Fazit**
## **Prozessassessment**
Dieses Abschnitt stellt eine kritische Bewertung des Projektverlaufs bezüglich der Einhaltung des Projektplanes und der Zielerreichung dar.
### Vorgehensmodelle
Die Auswahl eines passenden (adäquaten) Vorgehensmodells stellte eine zentrale Aufgabe zu Projektbeginn dar. Dabei galt es das Vorgehensmodell auf Grundlage des vorgegebenen zeitlichen Rahmens und der Teamgröße zu wählen. In Betracht kamen Usability-Engineering nach Rossol und Carroll sowie Rapid Contextual Design von C. Holzblatt. Der Szenario-basierte Ansatz nach Rossol und Carroll passte zur Problemstellung, war allerdings nicht auf die verfügbaren Ressourcen skalierbar. Rapid Contextual Design hingegen lässt sich aufgrund der Modularität flexibel auf die verfügbaren Ressourcen anpassen. Nicht zuletzt aus diesem Grund wurde das Vorgehensmodell Rapid Contextual Design gewählt.


### Projektmanagement und Ressourcenplanung
Die Planung des Projektes und die Aufwandsschätzung der durchzuführenden Aktivitäten stellte sich aufgrund mangelnder Erfahrung als eine Herausforderung dar. 
Das Team musste abwägen und entscheiden, welche Aktivitäten zu priorisiert sind und welche keinen oder nur geringen Erkenntnisgewinn für das Projekt bieten. Die praktische Umsetzung des Vorgehensmodells gibt dem Team die nötige Erfahrung, um bei zukünftigen Projekten fundiertere Entscheidungen treffen zu können.

### Evaluation                           
Im Projekt erfolgte die Planung der Evaluation auf Grundlage der vorhandenen Ressourcen. Die geplante Evaluation sah eine Sammlung und Auswertung sowohl qualitativer als auch quantitativer Daten vor. Aus Anfangs genannten Gründen konzentrierte sich das Team auf die Auswertung der quantitativen Daten. 
Verbesserungspotential zeigte sich bei der Evaluationsplanung in Bezug auf Formulierung und Definition der Aufgaben. Hier hätte eine klarer abgegrenzte Aufgabendefinition zu mehr Vergleichbarkeit bei der Task Performance der einzelnen Aufgaben geführt. Eine kleinteiligere Aufgabendefinition hätte zudem bei der Durchführung mehr Struktur zur Orientierung gegeben. Außerdem wäre es wünschenswert, die Gebrauchstauglichkeit des Systems mit weiteren Nutzern*innen (Stakeholdern) zu testen, um möglichst präzise und valide Ergebnisse zu erzielen. Dank guter Vorbereitung ließen sich bereits bei geringer Anzahl an Probanden in der Evaluation wichtige Probleme bei der Nutzung des Prototyps identifizieren. 

### Contextual Inquiries und Affinity Diagramm
Die Zusammenfassung und Strukturierung der aus den Contextual Inquiries gewonnenen Information erfolgte durch ein Affinity Diagramm. Die Diagrammerstellung sieht eine Teilnahme mehrerer Spezialisten mit unterschiedlichen Berufserfahrungen vor, wodurch die Betrachtung aus verschiedenen Perspektiven sichergestellt wird. In dem Projektkontext wurde das Diagramm nur durch die zwei Teammitglieder erarbeitet. Dennoch ergab sich ein bemerkenswerter Erkenntnisgewinn bei der Erstellung des Affinity Diagramm.    

### Teamkonstellation und Arbeitsweise 
Im Laufe des gesamten Projektes kommunizierte das Team auf wöchentlicher Basis und diskutierte dabei über die Arbeitsergebnisse und weitere notwendige Schritte zum Projektfortschritt. 
Außerdem hatte das Team die Möglichkeit sich bei der Durchführung der Interviews mit den Nutzer*innen und Stakeholdern persönlich zu treffen, was sich sehr positiv auf die Zusammenarbeit des Teams auswirkte. 
Während der Arbeit am Projekt wurden die Aufgaben anhand der Fähigkeiten und Stärken der beiden Teammitglieder verteilt. Gleichzeitig gewährten die regelmäßigen Reviews der Artefakte, dass beide Teammitglieder in jede Projektstufe involviert waren. 

Durch eine eigenverantwortliche Arbeitsweise und gegenseitige Unterstützung der Teammitglieder wurden in der Zusammenarbeit unnötige Diskussionen vermieden und eine gute Arbeitsorganisation hergestellt. 

## **Fazit**
Ziel des Projekts war es, entsprechend der inhaltlichen Ziele der Artothek Köln “die Barrieren im Zugang zu Kunst zu senken”. Barrieren zu senken beginnt bereits im digitalen Raum. Die Möglichkeit, den Service einzig über einen stationären Computer aufrufen zu können oder Unklarheit in der Handhabung der Website - z.B. fehlendes Feedback, keine Unterstützung, wenig unterstützung von Mentalter Modell durch Metaphern - kann schnell zum Ausschluss verschiedener Personengruppen führen. 
Dank des entworfenen Prototyps gelang es, einige der Barrieren in der Nutzung des Online-Service der Artothek zu reduzieren oder sogar ganz zu beseitigen. 

So wurden Landing Page und Online-Katalog in einem Endpunkt (Benutzungsschnittstelle) zusammengefasst, was für die Nutzer*innen in einem einheitlichen Design und somit zu einem besseren Benutzererlebnis führt.
Des Weiteren wurden Metaphern (Möglichkeit zur Aktivierung eines Herz-Symbols bei Favorisierung eines Werks) eingeführt, was zusätzlich die Gebrauchstauglichkeit des Systems erhöht.
Auf Basis der Favorisierungs-Funktion wurde außerdem ein Recommendation Engine eingebunden, der den Einstieg zur Nutzung des Services entschieden erleichtert. Neues zu entdecken nimmt so weniger Zeit in Anspruch.
Auch der Aufwand bei Reservierung und Ausleihe eines Werkes konnten im entwickelten Prototyp deutlich reduziert werden. Neben der Möglichkeit der Sprachsteuerung wurde auch die Nutzung des Online-Service von verschiedenen Plattformen wie z.B. WebApp, Android, iOS, Windows, Linux, macOS ermöglicht. Dies führt zu einer deutlichen Steigerung der Zugänglichkeit im Vergleich zum Anfangszustand. 

Aufgrund der komplexen Zielsetzung kann dieser Prototyp natürlich nur ein erster Schritt auf dem Weg zur umfangreichen Barrierefreiheit darstellen. So nahm sich das Team im Rahmen des Projektplans zunächst die Umsetzung der muss-Ziele vor. Bei weiterer Forschung und Entwicklung ist es notwendig, auch die soll- und kann- Ziele näher zu betrachten und umzusetzen. 
Zusätzlich sollten im weiteren Vorgehen eine größere Anzahl an Stakeholder*innen bei der Erfassung des Anfangszustands und der Evaluation des Zielzustandes einbezogen werden.
Wie die Evaluation des Prototypen verdeutlichte, sind Weiterentwicklungen hinsichtlich Layout, Terminologie und Navigation notwendig. Hier ist besonders die Verwendung des Icons zur Sprachsteuerung auf der Detailansicht eines Werkes zu überarbeiten.
Nicht alle zu Beginn genannten Barrieren des Online Service wurde im Projekt bearbeitet. So wurde kritisiert, dass kein ausreichendes Feedback bei der Nutzung des Services gegeben wird. Der Einsatz von Icons, die die Zustandsänderung visuell hervorheben (Werk noch nicht geliked = Herz grau, Werk geliked = Herz rot), kann als mögliche Lösung in Betracht gezogen werden. Abschließend sollte bei allen Verbesserungen des Online Service ein Augenmerk auf eine einheitliche Strukturierung, ein kohärentes Design und die Bedienung gängiger mentaler Modelle gelegt werden.

