Die Open Lego Robotik Plattform

# Willkommen im Wiki der Olero Plattform

### Die Idee

Ziel der Open Source Olero Plattform ist ein einfacher Einstieg für Kinder in die Welt der Robotik und des Programmierens auf Basis von LEGO Technik, angelehnt an das offizielle LEGO Mindstorms Produkt. Inspiriert von der Maker Szene setzt Olero dabei auf kostengünstige elektronische Standardkomponenten, LEGO Technik kompatible Bausteine aus dem 3D Drucker und kindgerechte Programmierung mittels visueller Block-basierter Programmiersprache.

## Die Elektronik

Als Herz der Olero Plattform dient ein [NodeMCU ESP8266-12E](https://de.wikipedia.org/wiki/ESP8266). An diesen werden mittels [I2C Schnittstelle](https://de.wikipedia.org/wiki/I%C2%B2C) weitere Module angeschlossen. Der Vorteil der I2C Verbindung ist, dass sich dadurch alle Bauteile kindersicher mit einem einheitlichen 4-poligen [JST Stecker](https://en.wikipedia.org/wiki/JST_connector) verbinden lassen.

Für die Stromversorgung aus dem LEGO sowie die Ansteuerung der LEGO Power Motors werden die Stecker der LEGO Power Functions verwendet. Diese Unterscheidung ist aus zwei Gründen sinnvoll: einerseits können so der LEGO Power Block sowie die LEGO Motoren direkt verwendet werden, andererseits unterscheidet sich so die 9V Betriebsspannung der Batterie und der Motoren von der 5V Betriebsspannung der Elektronikkomponenten und können nicht versehentlich vertauscht werden. 

[[Mehr zum Thema Elektronik...|Elektronik-(Deutsch)]]

## Die Software

Olero zielt auf Kinder ab, für die textbasierte Programmiersprachen wie C/C++ oder Lua noch zu komplex sind. Daher setzt Olero auf die visuelle Block-basierte Programmiersprache [Blockly](https://developers.google.com/blockly|Blockly) von Google. Blockly bildet alle Programmierkonstrukte wie Verzweigungen, Schleifen, Variablen, Operatoren, usw. als farbige Blöcke ab, welche aneinander gesteckt werden können. Um die Funktionen von Olero verwenden zu können wird Blockly um spezielle Robotik Blöcke erweitert. Blockly wird bereits von vielen edukativen Programmen wie [Scratch](https://scratch.mit.edu) verwendet und ähnelt auch jener visuellen Programmiersprache, wie sie von LEGO selbst in ihrem Robotik Produkt BOOST verwendet wird.

Programmiert wird im Web Browser, indem man sich direkt auf die Webseite des Olero Hub verbindet. Es ist also keine Installation zusätzlicher Software erforderlich.

[[Mehr zum Thema Software...|Software-(Deutsch)]]

## Die Bausteine

Olero verwendet LEGO Technik kompatible Bausteine, welche die elektronischen Komponenten enthalten. Dazu bietet Olero für alle Module 3D Druckvorlagen, die mit einem herkömmlichen 3D Drucker zuhause oder in einem Maker Lab selbst gedruckt werden können.

[[Mehr zum Thema Bausteine...|Bausteine-(Deutsch)]]
