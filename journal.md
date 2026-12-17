## TP 07

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 11:11 |  30 s | —           | 
| 1er run |       |  21 s |https://github.com/meelyyyg/demo-cicd-garconnet/actions/runs/49517930472/attempts/1|
| 2e run  |       |  15 s |https://github.com/meelyyyg/demo-cicd-garconnet/actions/runs/49517930472/attempts/2|

maven cache is not found - Pas de cache précédent, installation des dépendances
Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f - cache retrouvé et restauré depuis le premier job

Seule la branche 25 de la matrice va compiler car l'ordre est 21 puis 25 donc on saute l'étape de 21 ce qui retourne une erreur et on retente dans la deuxième valeur (25) du 'vecteur'
Commentaire présent dans le pom : 
        21, not 25: TP 07 builds this project on a JDK 21/25 matrix, and a floor at 25 would fail
        the 21 branch for nothing. The production image still runs on a 25 JRE.

Message d'erreur : [ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]

Pour moi, le job sera rouge car le path n'existe pas mais il sera peut être vert car on a enlevé le retour de l'erreur si le fichier is not found. Donc probablement rouge mais possiblement vert pour cette raison.

Selon les next, on implémente seulement la variable en question. 

Non utilisées : 

- malformed() 
- nextPatch()

Sinon je pense que le build passe 

Le build ne passe pas car le seuil minimal est de 78% pas 80.