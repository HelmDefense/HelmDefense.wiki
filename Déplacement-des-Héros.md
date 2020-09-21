# Le déplacement des héros
## Le déclenchement
La méthode __`move(Dir dir)` des [[héros]]__ est appelée tous les *ticks* où l'un des __contrôles de déplacement de héros__ est enfoncé par le joueur. C'est le __contrôleur des niveaux__ *(`LevelController`)* qui s'occupe de cela.

## La méthode
### Présentation
Cette méthode est assez __intéressante__ du point de vue de la __séquence__ car elle met en place une __première vérification__ *(si le héros est vivant)*, puis réalise __quelques traitements__ avec des appels variés, refait une __nouvelle vérification__ *(la position nouvellement calculée est valide)* et enfin termine sur une __action sans retour__.

### Le code
La __méthode__ est la suivante :
```java
public void move(Dir dir) {
	if (! this.isAlive())
		return;
	
	Location loc = dir.n(this.getLoc(), this.stat(Attribute.MVT_SPD) / GameLoop.TPS * this.getLevel().getGameloop().getSpeedness());
	if (loc.isInMap(this.getHitbox().getSize()))
		this.teleport(loc);
}
```

### Le diagramme de séquence
Voici le __diagramme de séquence__ simplifié *(au niveau des appels enchaînés pour obtenir la vitesse de jeu et la taille de l'entité, et la méthode `stat(Attribute)` qui calcule les `AttributeModifier` présents sur l'entité afin de renvoyer la statistique actuelle)* :

[![Diagramme de séquence du déplacement des Héros](https://github.com/HelmDefense/HelmDefense/blob/wiki/img/D%C3%A9placement%20des%20H%C3%A9ros.png)](https://github.com/HelmDefense/HelmDefense/blob/wiki/img/D%C3%A9placement%20des%20H%C3%A9ros.png "Cliquer pour voir en pleine résolution")