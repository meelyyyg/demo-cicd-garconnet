## TP 07

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | 11:11 |  30 s | —           | 
| 1er run |       |  21 s |https://github.com/meelyyyg/demo-cicd-garconnet/actions/runs/49517930472/attempts/1|
| 2e run  |       |  15 s |https://github.com/meelyyyg/demo-cicd-garconnet/actions/runs/49517930472/attempts/2|

maven cache is not found - Pas de cache précédent, installation des dépendances
Cache restored from key: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f - cache retrouvé et restauré depuis le premier job

Seule la branche 25 de la matrice va compiler car l'ordre est 21 puis 25 donc on saute l'étape de 21 ce qui retourne une erreur et on retente dans la deuxième valeur (25) du 'vecteur'

