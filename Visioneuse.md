# La grande fonction
Permettre de présenter les fiches avec le décodage effectué afin que les informations soient vérifiées et consolidées grâce à l'apport des inscriptions manuscrites.
## Les contraintes
1.  Faire en sorte que l'application soit simple 
  *  à utiliser 
  *  à installer
  *  à maintenir
 
Il nous a semblé qu'une application ****web**** pouvait seule répondre à ces contraintes.

1. Architecture
  * node.js sur clef USB avec SQLite pour mettre à jour les données.
  * La simplicité et la fiabilité de ces composants logiciels n'est plus à démontrer
  * **Tout** pouvoir mettre sur un clef USB - données et application - reste le paradigme idéal
  * SQLite set particulièrement pratique pour importer et exporter des fichiers structurés pour des feuilles de calcul

### La visionneuse est donc livrée sous la forme d'une clef USB qui contient les images des fiches, l'application et...
* 3 racines
  * L'une contenant les exécutables pour Linux
  * L'autre pour Windows
  * Et enfin une autre pour Apple

L'application consistant toujours en un serveur web pouvant être accessible de n'importe quel browser de n'importe où par le réseau, une tablette pourra aussi servir pour réaliser ces tâches de consolidation.
