# Fragestellung zum Audit 01
+ Problemstellung und Herleitung der Zielsetzung
+ Zielsetzungen sowie Begründung des Vorgehens zur Erreichung dieser 
+ Erläuterung der Abwägung der gewählten Methoden im Vorgehen
+ ggf. erste Modellierungen und Modellierungsbegründungen
+ Beispiele für Artefakte: Domänenmodell, Zielhierarchie, Projektplan, Alleinstellungsmerkmale, erste Risiken, Spezifikation des ersten technischen/architekturellen Proof-of-Concepts (PoC), ...
+ Deliverables für den 2. Audit (Projektplan)


# 1. Artefakte / Methoden

## 1.1. Projektplan
![projektplan_05.11.2021](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Projektplan_Artothek.png "Projektplan")

## 1.2. Domänenmodell Version 2.0

![domänenmodell_v2.0](https://github.com/JJJS777/EPWS2122KwintSchiller/blob/main/Artefakte/Untitled%20Diagram-Dom%C3%A4nenmodell.drawio.png "Domänenmodell")


## 1.3. Stakeholder Analyse

### Stakeholder Sammeln
+ Mitarbeiter*innen der Artothek
+ Künstler*innen
+ Versicherer
+ Interessenten
+ Öffentlichkeit / Bevölkerung
+ Mitglied/Kunde
+ Träger
+ Verein
+ Museum 
+ Förderer
​​+ Publikum Ausstellung (Ausstellung in einem/er Museum, Galerie ect., zu dem die Artothek gehört )
+ Passive Betrachter, sekundäre Nutzer ( z.B. wenn ein Bild in einem Foyer/Warteraum hängt )
+ andere Artotheken
+ Kunstszene?

### Fragen
+ Erfordernis: eine Stakeholder hat doch mehrer Nutzungskontext. Muss dann immer jeder Nutzungskontext durchgearbeitet werden?
+ Objektbereich: System oder dessen Merkmale: denn Merkmale klar benennen, z.B. Kunden Frontend, Mitarbeiter Frontend, Datenbank etc. oder ist das schon zu technisch?
+ bei der SA schon das zu entwickelnde System ( bereits eingegrenzt ) betrachten oder den gesamten Kontext? Beispiel: Publikum, Interessent, Förderer spielt für das System erstmal eine untergeordnete Rolle aber für den gesamten Artothek kontext interessant.

### Tabelle
<table>
  <tr>
   <td>
    <strong>Bezeichnung</strong>
   </td>
   <td>
    <strong>Bezug zum System</strong>
   </td>
   <td>
    <strong>Objektbereich</strong>
   </td>
   <td colspan="2" >
    <strong>Erfordernis/Erwartung</strong>
   </td>
  </tr>
  <tr>
   <td align="center" colspan="5" >
    <strong>Artothek</strong>
   </td>
  </tr>
  <tr>
   <td>
    <strong>Artothek Köln, </strong>
<strong>andere Artotheken</strong>
   </td>
   <td>
    Anspruch, Interesse,
    Anteil
   </td>
   <td>
    System
   </td>
   <td colspan="2" >
    Das System muss die Nutzbarkeit und Zugänglichkeit für eine in Bezug auf ihre Fähigkeiten möglichst weit gefasste Gruppe von Menschen gewährleisten / Beitrag zu dem kulturellen Bildungsauftrag zu leisten.
   </td>
  </tr>
  <tr>
   <td>
    <strong>Artothekenverband</strong>
   </td>
   <td>
    Interesse, Anspruch
   </td>
   <td>
    System,
    Ausleihe
   </td>
   <td colspan="2" >
    Das System muss Kunstverleih in Deutschland als wertvolles Bildungs- und Kulturangebot bekannt zu machen / Beitrag zu dem kulturellen Bildungsauftrag zu leisten.
   </td>
  </tr>
  <tr>
   <td>
    <strong>MitarbeiterInnen Artothek</strong>
   </td>
   <td>
    Anteil, Interesse, Anspruch
   </td>
   <td>
    System
   </td>
   <td colspan="2" >
    Das System muss den Arbeitsablauf leichter zu machen / Reduzierung des Arbeitsaufwandes.
   </td>
  </tr>
  <tr>
   <td align="center" colspan="5" >
    <strong>Einzelne Personen/Personengruppen</strong>
   </td>
  </tr>
  <tr>
   <td>Bevölkerung, Interessent (Teilmenge von Bevölkerung)
   </td>
   <td>
    Anrecht, Anspruch, Interesse
   </td>
   <td>
    System, Verleih
   </td>
   <td colspan="2" >
    Das System muss das Angebot der Artothek in Bezug auf die individuellen Fähigkeiten der einzelnen Bevölkerungs-(Gruppen, usw?) zugänglich machen/ Ein System, mit dem der Verleihvorgang effektiv abläuft. 
   </td>
  </tr>
  <tr>
   <td>Künstler*innen
   </td>
   <td>
    Anrecht, Anspruch, Anteil, Interesse
   </td>
   <td>
    System 
   </td>
   <td colspan="2" >
    Das System muss die Werke der Künstler korrekt präsentieren/ Mit hoher Effizienz Kunst der Artothek zur Verfügung stellen
   </td>
  </tr>
  <tr>
   <td>Mitglied/Kunde
   </td>
   <td>
    Anrecht, Anspruch, Anteil, Interesse
   </td>
   <td>
    System
   </td>
   <td colspan="2" >
    Das System muss einen unkomplizierten und effizienten Verleihvorgang ermöglichen/ die Gebrauchstauglichkeit bei der Nutzung soll möglichst hoch sein
   </td>
  </tr>
  <tr>
   <td align="center" colspan="5" >
    <strong>Organisationen</strong>
   </td>
  </tr>
  <tr>
   <td>Versicherer
   </td>
   <td>
    Anrecht, Interesse, Anteil
   </td>
   <td colspan="2" >
    System
   </td>
   <td>
    Das System muss nie Nutzer*in hinreichend über den Umgang mit Bildern der Artothek aufklären (was darf man nicht usw. ) / Die Aufklärung über die Nutzung der Bilder möglichst umfangreich und früh stattfindet
   </td>
  </tr>
  <tr>
   <td>Träger
   </td>
   <td>
    Anrecht, Anspruch, Interesse
   </td>
   <td colspan="2" >
    System
   </td>
   <td>
    Das System muss die Nutzbarkeit und Zugänglichkeit für eine in Bezug auf ihre Fähigkeiten möglichst weit gefasste Gruppe von Menschen gewährleisten / Beitrag zu dem kulturellen Bildungsauftrag zu leisten. <em>(Bemerkung: unterschiedliche Träger ggf. Unterschiedliche Erfordernisse / Erwartungen)</em>
   </td>
  </tr>
</table>


## 1.4. Festlegung der Nutzungskontexte

### Benutzer(Gruppen) in Bezug zu unserem System
Aus der Stakeholderanalyse und dem Domänenmodell ergaben die drei Haupt-Benutzergruppen:
+ Kund*innen: _Fokus für unser Projekt_
+ potenzielle Kund*innen / Interessierte: _Fokus für unser Projekt_
+ Mitarbeiter*innen: _wird ggf. grob beschrieben_
+ Künstler*innen: _wird nicht beschrieben_

## 1.5. Zielhierarchie

### Strategische Ziele
+ Zugang zur Kunst für ein breites Publikum zu gewährleisten / ermöglichen (muss)
+ Unterstützung und Förderung regionaler und überregionaler Künstler (muss)
+ Menschen mit Behinderung einen einfachen Zugang zur Kunst Werkauswahl der Artothek(en) ermöglichen (muss)
+ Kultur und Bildungsangebot einem möglichst breit gefasstem Publikum näher zu bringen (soll)
+ einen Austausch zwischen Kunstinteressierten (Kommunikationsort) zu realisieren (kann)
+ Vernetzung der Artotheken  (Mitglieder des Artothekenverbandes) (kann)

### Taktische Ziele
+ Verbesserung der Nutzbarkeit und Bedienbarkeit des Arthothek-Ausleihservices (Kundensicht) (muss)
+ Reduzieren des Aufwandes und der Barrieren bei Reservierung und Ausleih eines Werkes der Artothek Köln (muss)
+ Verbesserung der Nutzbarkeit und Bedienbarkeit des Arthothek-(Ausleih)-Services (Artothek aus Mitarbeitersicht) (kann)
+ Urheberrechtsproblem beseitigen, sodass alle Werke mit einem Bild präsentiert werden (kann)

### Operative Ziele
+ Entwickeln einer qualitativ hochwertigen Benutzungsschnittstelle durch iteratives gestalten auf Basis von Ergebnissen der gewählten Evaluationsmethoden
+ Verstehen und Festlegen der Nutzungskontexte (in Artothek, Ausleiher...)
+ Identifikation von Use Cases
+ Problemidentifikation bei den Verleih- und Ausleihvorgängen
+ Durchführung der Kontextbezogenen Interviews 
+ Festlegen funktionaler, non-funktionaler und organisationaler Nutzungsanforderungen
+ Designkonzept und Prototyping, Durchführung der Tests
