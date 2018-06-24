# TX- und TXT Controller
Der TX-Controller wird immer über ein 1:1 gecrimptes Flachbandkabel am 6-poligen
Stecker angeschlossen. Der TXT-Controller wird immer über ein 1:1 gecrimptes
Flachbandkabel am 10-poligen Stecker angeschlossen.
Die fischertechnik Firmware der beiden Controller beherrscht leider keinen Multi-
Masterbetrieb am I²C-Bus. Deshalb können nicht mehrere TX- oder TXT-Controller
über den I²C-Bus zusammengeschaltet werden.
Mit der CFW-Firmware kann der TXT-Controller als Slave-Device programmiert
werden. In diesem Fall lassen sich mehrere fischertechnik Controller
zusammenschalten.