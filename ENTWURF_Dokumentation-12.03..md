Erkennen Flächenberechnung von Oberflächenwassern


Ideen zur Verarbeitung der Sentinel-1 Satellitendaten
-	**Berechnung der Wasseroberfläche eines Sees**
-	Starkregenereignisse
-	Fluten / Ebbe&Flut
-	Schrumpfung von Waldflächen (Brände/Borkenkäfer)
-	Eisalter
-	Bodennutzung
-	Gletscherveränderung/Eisabschmelzung
-	Trockenperiode und folgenede Wasserknappheit in Stauseen o.Ä.


**Ziel**
-	Ziel ist das Schreiben eines Programmes mit Java, dass Satellitenbilddaten des Sentinel-1 der ESA verarbeitet
	Das Programm soll, ausgehend von zwei zeitversetzt aufgenommenen Bildern des gleichen Gebietes, 
	auf zwei Bildern die selbe Wasserfläche erkennen. Von diesen soll die Fläche bestimmt und verglichen werden.
	Mithilfe des Programmes sollen saisonale Wasserstandsdifferenzen oder lang- bzw. mittelfristige Wachstums- und
	Schrumpfungstendenzen erkannt werden können.

**Umsetzung**
-	Laden der Datei in Programm
		_Die Datei (https://scihub.copernicus.eu/dhus/odata/v1/Products('03db4191-12b0-4802-9df5-192d5562a478')/$value)
		 soll geladen werden und die einzelnen Farbwerte in einen Array eingefügt werden
		_
-	Glätten und Einfärben in S/W (vorher Grautöne)
		_Das glätten entfernt aus der nahen Umgebung farbliche Ausreißerpixel, indem jeweils der 
		 der Mittelwert der acht umgebenden und dem Pixel selbst als neuer Farbwert für jedes Pixel genommen
		 wird. 
		_MakeBlack färbt alle Pixel in Schwarz (255) oder Weiß (0) ein. Dies ist abhängig von einem 
		 Schwellenwert des Grautons (aktuell 150). Damit sollen irrelevante Schattierungen etc. entfernt
		 werden und nur die dann schwarzen Wasserflächen bestehen bleiben.
-	Erkennen des Sees und Auswahl eines Punktes aus dem See
-	Flood/Seed-and-grow zum Zählen aller Pixel innerhalb des Sees
-	Durch Pixelanzahl berechnen der Fläche