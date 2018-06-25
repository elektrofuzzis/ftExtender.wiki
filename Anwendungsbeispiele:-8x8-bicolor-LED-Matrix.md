Die 8x8 BiColor LED Matrix von Adafruit ist eine LED Matrix bestehend aus 64 Pixeln. Jedes Pixel besteht aus einer 2-Farb-LED und kann somit die Farben rot, grün und orange darstellen. Die Ansteuerung der LED Matrix erfolgt über den I²C-Bus mit einem 5V-Signal. 

<p align="center"><img src="https://github.com/elektrofuzzis/ftExtender/wiki/img/8x8bicolor.jpg" alt="8x8 bicolor LED Matrix" width="400"></p>

Da eine Versorgungsspannung benötigt wird, erfolgt der Anschluss am 14-poligen Stecker:

<p align="center"><img src="https://github.com/elektrofuzzis/ftExtender/wiki/img/8x8bicolor_14pol.png" alt="Schaltplan für den Anschluss der Matrix am 14-poligen Stecker" width="200"></p>

Adafruit hat neben der beschriebenen 8x8-BiColor Matrix auch noch einfarbige Matrizen, Bargraphs und 7-Segmentanzeigen im Programm. Das elektrische Anschlussschema und der verwendete I²C-Bus-Steuerbaustein ist für alle Typen gleich. Der ROBOPro-Treiber funktioniert mit allen 8x8-Matrizen. Bei den anderen Typen funktioniert die Ansteuerung des I²C-Bus-Steuerbausteins und das Ein- und Ausschalten einzelner LEDs.


Links:
* [RoboPro-Treiber für die 8x8 bicolor Matrix](https://github.com/elektrofuzzis/ftpiLED)
* [Eine ausführliche Beschreibung der LED-Matrix- und 7-Segmentanzeigen von Adafruit](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-led-backpack.pdf)


[<<< zurück zu OLED-Display](https://github.com/elektrofuzzis/ftExtender/wiki/Anwendungsbeispiele:-OLED-Display)

[>>> weiter zu Sparkfun 7-Segmentanzeige](https://github.com/elektrofuzzis/ftExtender/wiki/Anwendungsbeispiele:-Sparkfun-7-Segmentanzeige)

<table noborder>
<tr>
<td><a href="https://github.com/elektrofuzzis/ftExtender/wiki/Anwendungsbeispiele:-OLED-Display"><<< zurück zu OLED-Display</a></td>
<td><a href="https://github.com/elektrofuzzis/ftExtender/wiki/Anwendungsbeispiele:-Sparkfun-7-Segmentanzeige">>>> weiter zu Sparkfun 7-Segmentanzeige</a></td>
</tr>
</table>