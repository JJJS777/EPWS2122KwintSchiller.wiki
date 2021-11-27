# Fragestellung zum Audit 02

+ Weiterentwickelte Projektrisiken, Typen von Projektrisiken können beispielsweise sein:
+ Architekturell
+ Kommunikation / Interaktion von Anwendungsobjekten
+ Technisch
+ Kompetenzorientiert
+ Begründung der Auswahl der PoCs, dazu, wie gut sie die Projektrisiken abdecken und auch Feedback zu Code, Feedback zu Spezifikation der PoCs
Deliverables für den 3. Audit (Projektplan)


# 1. Artefakte / Methoden

## 1.1. Statistische Daten der aktiven Nutzer der Arthotek (2019)

Insgesamt: 
		


### Tabelle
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

Fazit: Anhand von oben genannten Zahlen ist es deutlich erkennbar, dass fast die Hälfte der Nutzer (49%) sind im  Alter 50 -80 Jahre. Anhand dessen kann man zum Schluss kommen, dass das Angebot der Artothek aus irgendeinem Grund nicht sehr attraktiv für jungere Generationen ist.


## 1.2. Erste Erfordernisse / Anforderungen
 
Erfordernisse
 
		 	 	 		
+ „Der Nutzer muss einfache Bediengungen für eine Kunstausleihe haben, um ein gewünschtes Werk unkompliziert ausleihen zu können“ 			
+ „Der Nutzer muss die Möglichkeit haben die Website und Online-Katalog zu nutzen, um einen Vorauswahl zur nächsten Ausleihe treffen zu können“ 				
+ „Der Online-Katalog muss regelmäßig (alle 5-10 Minuten) aktualisiert werden, um immer einen aktuellen Ausleihstatus des Werkes abrufen zu können“ 
 
 			
Anforderungen	
		
+ “Der Nutzer muss am System eine Möglichkeit haben, nach Anfangsbuchstaben eines Künstlers suchen zu können”
+ “Der Nutzer muss am System eine Möglichkeit haben, eine Suche fehlerfrei durchführen zu können”
+ “Der Nutzer muss am System eine Möglichkeit haben ein Werk, unter anderem nach folgenden Kriterien (Farben, Motive) zu suchen”
+ “Der Nutzer muss am System eine Möglichkeit haben ein Werk reservieren zu können”
+ “Der Nutzer muss am System eine Möglichkeit haben, die Geeignetheit eines Werkes in eigenem Raum ausprobieren zu können ”
+ “Der Nutzer muss am System eine Möglichkeit haben ein Bild hochzuladen ”
+ “Der Nutzer muss am System eine Möglichkeit haben, den Maßstab eines Werkes verändern zu können ”
+ “Der Nutzer muss am System eine Möglichkeit haben, den Maßstab eines Werkes verändern zu können ”
+ “Der Nutzer muss am System eine Möglichkeit haben, ein Kunstwerk für die Ausleihe vorbestellen”



## 1.3. Risiken und PoCs

** + Risiken in der Projektdurchführung**

_keine Erfahrung mit dem Vorgehen Rapid Contextual Design_

Das gewählte Vorgehensmodell RCD basiert auf dem Vorgehensmodell Contextual Design und hat das Ziel den Benutzer so früh wie möglich in Designprozess zu involvieren und gleichzeitig bestehende gewöhnliche Organisationsmethoden und Abläufe zu behalten. Eine Zentrale Rolle bei der Durchführung dieses Vorgehensmodells spielen Interviews und Interpretation der Interview, Erstellung von Affinitätsdiagrammen, paper Prototypes und Mockup Design und deren Tests. 

Da das gewählte Vorgehensmodell und die benutzen Methoden zum Teil für die Teammitglieder neu sind, werden zusätzliche Ressourcen für die Auseinandersetzung mit den Techniken des RCD  geplant. 

_Erstellung eines Affinity Diagrams_

Bei der Arbeit an dem AD wird das Einbeziehen mehrerer Personen(insbesondere Stakeholders) erforderlich. Außerdem müssen,  bei einer Erstellung eines AD in kleineren Gruppen,  zeitliche Ressourcen eingeplant werden. 

“Dies ist Ihre schnellste und beste Methode, um alle Probleme Ihrer Benutzerpopulation anzuzeigen. Das Systemdesign muss einen ganzen Markt oder eine ganze Benutzergruppe ansprechen.”

_keine Erfahrung mit Implementierung der interaktiven Systeme  für Menschen mit Behinderung_

Einer der Fokuspunkten des zukünftigen Systems ist die Implementierung einer Funktion, die den Menschen mit Behinderung einen Zugang zum Angebot zu der kölner Artothek ermöglicht. 
Eine solche implementierung erfordert spezielles Wissen/Erfahrung in dem Bereich, was zu dem Zeitpunkt der Projektplanung nicht vorhanden ist. 
Um die geplante Funktionen umzusetzen, werden die Ressourcen um die tiefere Einarbeitung in die Algorithmen, Techniken und bestehende Bibliotheken vorgesehen. 
 
_das Ausfallen einer der Teammitglieder_

Eine durchgehende Leistung beider Teammitglieder spielt bei einer Teamgröße von zwei Personen eine sehr Große Rolle. Falls ein Teammitglied nicht in der Lage ist, für einen bestimmten Zeitraum seine/ihre Aufgabe durchzuführen, besteht ein großes Risiko, dass das ganze Projekt scheitert und das der Projektplan nicht eingehaltet werden kann.

Um dieses Risiko zu minimieren, wird es vorgesehen, einige Methoden aus dem Vorgehensmodell zu entfernen (wie Beispielsweise: die Anzahl an Interviews/Tests zu verringern), um den Aufwand zu reduzieren und trotzdem zu dem Projektende eine gute Leistung zu bringen.  

** + Risiken aus der Domäne**

_Scheiterung bei der Kommunikation/Unterstützung mit der Artothek_

Eine erfolgreiche Durchführung des Projektes hängt unter anderem von der Kommunikation des Teams mit dem wichtigsten Stakeholder - Artothek. Die Information, die das Team aus den Treffen mit der Artothek gewinnt,  ist sehr wertvoll,  und kann aus einer anderen Quelle schwer zu bekommen sein.  Scheiterung der Kommunikation oder fehlende Unterstützung der Artothek gehört natürlich auch zu den Risiken bei der Projektdurchführung. 



 
 
 
 
 
 

