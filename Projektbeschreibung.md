# 1 Vorstellung des Projekts
In diesem Projekt soll eine neue Funktion für die Sprachsteuerung Alexa entwickelt werden. Dabei geht es um einen Alexa-Skill welcher mithilfe der Akinator-API Personen erraten soll. Dabei wird dieser Alexa-Skill ohne den Amazon web Service (AWS) entwickelt. Es wird geprüft welche Auflagen erfüllt sein müssen um einen Skill ohne AWS veröffentlichen zu können. Auch soll ein Template entstehen mit welchem man Alexa-Skills erstellen kann und möglichst einfach mit einer beibiegen API verbinden kann.

# 2 Eckdaten
Dieses Projekt wird in Verbindung mit dem Studienmodul ”Communications Engineering“ der Fakultät Informatik, an der Hochschule für angewandte Wissenschaften Coburg umgesetzt.
Die Umsetzung des Projekts muss im Zeitraum vom 29.03.2017 bis 07.07.2017 erfolgen und mit einer Projektdokumentation abgeschlossen werden. 
Für die Umsetzung ist der Student Timo Purzner verantwortlich.

# 3 Projektziele
Am Ende des Projekts soll ein Alexa-Skill entstehen welcher zum einen als Fertige App veröffentlicht werden kann, als auch als Template mit welchem einfach neue Alexa-Skill entwickelt werden können mit besonderem Blick auf APIs. Auch soll dieser Skill ohne den AWS laufen.
In den folgenden Kapiteln werden die einzelnen Teilziele beschrieben.
## 3.1 Alexa-Skill ohne AWS
Amazon bietet zum Hosten eines Alexa-Skills einen eigenen dienst an. Da dieser Dienst Geld kostet, soll der in diesem Projekt entwickelte Skill auf einem eigenen Server laufen. Dazu wird betrachtet welche Kriterien zu erfüllen sind damit ein Skill veröffentlicht werden kann.
## 3.2 Entwicklung des Skills
Es soll der Alexa-Skill „Alexinator“ in Node.js entwickelt werden, dieser Skill soll mit Hilfe der Akinator-API Personen erraten, dies geschieht anhand einiger Fragen. Dabei müssen folgende Funktionen umgesetzt werden:
-	Akinator Session aufbauen
-	Fragen von Akinator vorlesen
-	Antwort des Spielers an Akinator senden
-	Gewinn Erkennung
-	Karten auf dem Smartphone des Spielers anzeigen
Dabei muss viel auf asynchrone Programmierung geachtet werden da der Sprachassistent erst eine Frage von der Akinator-API erhalten muss, um diese an den Spieler weiterzugeben.
Der Skill soll so entwickelt werden das der Akinator-API teil ohne viel Aufwand durch eine andere API ersetzen werden kann, diese andere API soll eine beliebige Aufgabe erfüllen.
# 4 Grenzen des Projekts
Es wird nur ein Alexa-Skill entwickelt, auch wenn dieser so geschrieben werden soll das ohne viel Aufwand auch eine andere API eingesetzt werden kann.

# 5 Projektrisiken
Ein Risiko ist die Abschaltung des Akinator-Dienstes, ohne diesen kann keine App entwickelt werden welche Personen anhand einiger Fragen erraten kann. Doch da dieser schon seit einigen Jahren läuft, ist dies sehr unwahrscheinlich.
Die Erstellung eines Abstrakten Alexa-Skills in dem ohne großen Aufwand jede API eingesetzt werden kann, könnte ein zu großer um umständlicher Prozess werden. Dann wird ein Alexa-Skill entstehen welcher nur auf die Kommunikation mit der Akinator-API ausgelegt ist.
