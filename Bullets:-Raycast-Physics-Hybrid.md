Ok, j'ai trouvé un moyen d'être sur à 99% qu'aucune balle passe complètement à travers l'environnement. Au lieu d'utiliser les collisions de la physique de Unity pour obtenir l'event d'impact d'une balle, j'utilise maintenant une méthode hybride. Chaque balle, à chaque frame, fait un raycast de sa position précédente à sa position actuelle, si le raycast frappe quelquechose, ça veut dire que l'event d'impact devrait trigger.

Le problème avec les collisions des Unity, c'est que si d'une frame à l'autre, un collider dynamique bouge d'un côté à l'autre d'un autre collider, le système de collision enregistre pas l'event. Même en mode Continuous Dynamic!

Avec cette nouvelle technique, ça devient de plus en plus stressant d'être obligé de faire ce jeu dans un browser. Mais après quelques tests, ça a l'air pas pire pentoute!

![](https://github.com/pgrenon1/DesFoisJsuisFache/blob/master/Assets/HybridCollision-export.png)