# Architecture
Nous utilisons ce scanner iRiscan Book 3

![iriscan book 3](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/Peekaboo/iriscan.jpg)

L'idée est de faire défiler le carton perforé sur le dispositif selon le principe suivant 

![principe](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/Peekaboo/principe.jpg) 

Pour piloter le scanner, un servomoteur peut facilement manipuler l'unique bouton de l'iriscan.
Des moteurs pas à pas se chargent de faire défiler le carton par la rotation de galets en élastomère enfilés sur une tige en acier de 5mm de diamètre. Ces galets sont imprimés.

La logique de commande est assurée par un Arduino Uno.

Une carte [Adafruit](https://www.adafruit.com/products/1438) assure l'interface avec les moteurs. 