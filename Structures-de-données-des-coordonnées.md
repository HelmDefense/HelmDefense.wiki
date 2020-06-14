# Les structures de données avancées des coordonnées
## L'objectif
Le but était de construire un ou plusieurs __format(s) de données__ utiles à la manipulation de __coordonnées `(x, y)`__. La première étape était donc d'avoir une classe *([`Location`](#location))* englobant un __`x`__ et un __`y`__. Les coordonnées sont ainsi exprimées en cases *(avec 1 case = 64 pixels à l'affichage)* et sont __décimales__ afin de pouvoir être situé __entre 2 cases__. Nous avons ensuite eu besoin d'une autre structure de donnée, pour représenter __une distance entre deux points__ *(ex : pour les déplacements)* : La classe *([`Vector`](#vector))*. Comme ces deux classes représentaient des __coordonnées__, nous avons extrait une interface *([`Coords`](#coords))*, __implémentée__ par ces deux classes. Enfin, nous avons eu besoin de __gérer les collisions__ entre les entités *(ex : pour les projectiles)*, nous avons donc choisi de créer une classe *([`Hitbox`](#hitbox))*, implémentant également l'interface [`Coords`](#coords).

## Les utilisations
Ces différentes classes __assez présentes__ dans notre code, étant donné que __toutes les entités__ ont une [`Location`](#location) et une [`Hitbox`](#hitbox). Les __projectiles__ *(sous-type des entités)* possèdent en plus un [`Vector`](#vector) définissant leur déplacement. De plus, certaines autres classes du modèle utilisent ces format, comme la classe __`Cell`__ *(qui représente une cellule du graphe utilisé pour effectuer des calculs de déplacements (BFS))*, de nombreuses __[`Action`](Actions)__, la __`GameMap`__ *(pour les positions d'apparition et la cible)*, etc...

## Les structures
### `Coords`
#### Présentation
Cette interface de présente simplement une notion de coordonnées `x` et `y`.

#### Les méthodes
Les seules méthodes communes aux coordonnées sont :
```java
public double getX();
public double getY();
```

#### Implémentations
Les trois classes qui implémentent cette interface sont : `Location`, `Vector` et `Hitbox`.

### `Location`
#### Présentation
Cette classe permet de représenter __un point__ au sens mathématique du terme et possède donc un __attribut `x` et `y`__ ainsi que de nombreuses __méthodes utilitaires__ pour effectuer des calculs. Lorsqu'une méthode ne revoie pas de résultat particulier, nous avons décidé de __renvoyer l'objet lui-même__ afin de pouvoir __enchaîner les appels__, comme par exemple *`Location loc = new Location(3, 5).add(6, 1).center();`*.

#### Les méthodes
* __Addition__ / __soustraction__ entre coordonnées *(y compris avec un vecteur)* :
  ```java
  public Location add(Coords coords);
  public Location add(double x, double y);
  public Location subtract(Coords coords);
  public Location subtract(double x, double y);
  ```
* __Multiplication__ par un réel :
  ```java
  public Location multiply(double factor);
  ```
* __Arrondir__ / __centrer__ / __mettre à zéro__ une `Location` :
  ```java
  public Location round();
  public Location center();
  public Location zero();
  ```
* __Copier__ la `Location` *(la location renvoyée aura donc les mêmes coordonnées mais ne sera pas liée à l'ancienne)* :
  ```java
  new Location(Coords coords);
  new Location(double x, double y);
  public Location copy();
  ```
* Calculer la __distance__ entre deux `Location` *(la méthode utilise une racine carrée qui est lourde et il vaut mieux enregistrer son résultat si on doit l'utiliser à plusieurs reprises)* :
  ```java
  public double distance(Location loc);
  ```
* Vérifier que la `Location` __est dans la map__ *(possibilité de fournir une taille pour vérifier que la taille entière est comprise dans la map)* :
  ```java
  public boolean isInMap();
  public boolean isInMap(Size size);
  public boolean isInMap(double dx, double dy);
  ```
* __Transformer__ la `Location` en `Vector` :
  ```java
  new Vector(Coords coords);
  public Vector toVector();
  ```
* Vérifier l'__égalité__ de deux `Location` de manière stricte ou en passant par les centres :
  ```java
  public boolean equals(Location loc);
  public boolean equalsCenter(Location loc);
  ```

De plus, cette classe possède de __nombreux accesseurs__ pour obtenir les coordonnées sous de multiples formes *(brut, pixel, arrondi, etc...)* ainsi que __deux mutateurs__ pour les modifier. Les coordonnées sont stockées dans des __`Property` de `JavaFX`__ et peuvent donc être liées et écoutées.

#### Exemples d'utilisation
L'exemple d'utilisation le plus classique est la __vérification de la distance__ entre deux `Location`, ou encore le __déplacement des [[attaquants|Attaquant]]__.

> ```java
> Location loc = this.entity.getLoc();
> for (Entity e : action.getLvl().getEntities())
> 	if (e.getLoc().distance(loc) <= this.range)
> 		e.gainHp((int) (e.stat(Attribute.HP) * this.healingPercentage));
> ```
> *__Exemple d'utilisation :__ La capacité de soin des entités à proximité (simplifiée)*

### `Vector`
#### Présentation
Cette classe permet de représenter __un vecteur__ au sens mathématique du terme. Elle possède ainsi un __attribut `x` et `y`__ et des __méthodes de calcul__ comme les `Location`. Sur le même principe, les méthodes renvoyant `void` ont été remplacées pour __renvoyer l'objet__ lui-même pour __enchaîner les appels__.

#### Les méthodes
* __Ajouter__ / __soustraire__ des `Vector` :
  ```java
  public Vector add(Coords coords);
  public Vector add(double x, double y);
  public Vector subtract(Coords coords);
  public Vector subtract(double x, double y);
  ```
* __Multiplier__ / __diviser__ le vecteur par un réel :
  ```java
  public Vector multiply(double factor);
  public Vector divide(double factor);
  ```
* Prendre la __négation__ du vecteur :
  ```java
  public Vector negate();
  ```
* __Copier__ le vecteur *(le vecteur renvoyé aura donc les mêmes coordonnées mais ne sera pas lié à l'ancien)* :
  ```java
  new Vector(Coords coords);
  new Vector(double x, double y);
  public Vector copy();
  ```
* Calculer la __norme__ *(longueur)* du vecteur *(la méthode utilise une racine carrée qui est lourde et il vaut mieux enregistrer son résultat si on doit l'utiliser à plusieurs reprises)* :
  ```java
  public double length();
  ```
* Calculer l'__angle__ *(par rapport à l'axe)* en radians *(sauf si précisé en degrés)* :
  ```java
  public double angle();
  public double angle(boolean degrees);
  ```
* __Transformer__ le `Vector` en `Location` :
  ```java
  new Location(Coords coords);
  public Location toLocation();
  ```

#### Exemples d'utilisation
Un exemple assez intéressant de l'usage des `Vector` est le __calcul de la trajectoire__ des `Projectile`s.

> ```java
> // LivingEntity source, Location target, double angle
> Location loc = source.getLoc();
> double d = target.distance(loc), a = Math.acos((target.getX() - loc.getX()) / d);
> if (Math.asin((target.getY() - loc.getY()) / d) < 0)
> 	a += (Math.PI - a) * 2;
> a += Math.toRadians(angle);
> this.vector = new Vector(Math.cos(a), Math.sin(a));
> ```
> *__Exemple d'utilisation :__ Initialisation de la trajectoire des projectiles à partir d'une entité vers une position avec un angle de décalage (simplifiée)*

### `Hitbox`
#### Présentation
Cette classe représente __un rectangle__ au sens mathématique du terme. Elle est constituée de __deux attributs__ : Une `Location` *(centre)* et une `Size` *(largeur et hauteur)*. Contrairement aux autres, elle ne possède aucune méthode renvoyant l'objet lui-même. Il est possible de __"bloquer la `Location`"__ *(action irréversible)* pour faire en sorte que l'accesseur renvoie __une copie__ de la `Location` à la place de l'originale, afin de pouvoir __partager__ la `Hitbox` liée à la `Location` d'un entité en gardant la `Location` __protégée__.

#### Les méthodes
* Vérifier le __chevauchement__ de deux `Hitbox` :
  ```java
  public boolean overlaps(Hitbox other);
  ```
* Vérifier qu'un point est __contenu__ dans la `Hitbox` :
  ```java
  public boolean contains(Coords coords);
  public boolean contains(double x, double y);
  ```

De plus, cette classe dispose de __nombreux accesseurs__ pour obtenir les données sous __plusieurs formes__ *(centre, min / max, dimensions, etc...)*. Il n'y a cependant __aucun mutateur__, il est nécessaire de __modifier directement__ la `Location` du centre, et la taille __ne peut pas être modifiée__.

#### Exemples d'utilisation
L'exemple le plus évidant est bien entendu __les collisions entre les entités__, comme par exemple les projectiles.

> ```java
> for (Entity e : this.getLevel().getEntities())
> 	if (this.source.isEnemy((LivingEntity) e) && this.getHitbox().overlaps(e.getHitbox()))
> 		this.attack((LivingEntity) e);
> ```
> *__Exemple d'utilisation :__ La collision des projectiles (simplifiée)*

## Un exemple plus complet
Ces différentes structures relatives aux coordonnées sont conçues pour pouvoir __être utilisée ensemble__ et ainsi __simplifier des problèmes__ complexes en les décomposant en __tâches plus simples__. Dans cet exemple, le but est de __faire avancer une entité__ vers une `Location` selon sa __vitesse de déplacement__.

Nous appelons `loc` la __`Location` actuelle de l'entité__ et `l` son __objectif__. La première étape est de __calculer le `Vector` entre ces deux positions__, ainsi que la __distance `d` à parcourir__. Pour calculer un __vecteur unitaire__ ayant la même direction, il faudrait diviser ce vecteur par `d`, puis mettre à l'échelle ce vecteur unitaire en le multipliant par la __vitesse en case par tick__ pour obtenir le __vecteur de translation de notre déplacement__.

Cependant, effectuer une division puis une multiplication ne serait __pas optimisé__, en effet il vaut mieux d'abord __calculer notre facteur__ de mise à l'échelle en case par tick, le __diviser par `d`__ et enfin __multiplier notre vecteur__ par le résultat. Ainsi, pour obtenir ce facteur, nous avons la __vitesse de déplacement__ de l'unité *(en case par seconde)*, qu'il nous suffit de __diviser par les TPS__ *(en tick par seconde)* pour avoir des __case par seconde__.

Enfin, la dernière étape dans l'exemple consiste à __vérifier__ que notre déplacement ne nous a pas fait __dépasser notre objectif__, de ce revient à rechercher si la __norme de notre vecteur__ final est supérieure à la __distance initiale__ à parcourir.

> ```java
> Location loc = this.entity.getLoc(), l = this.movingTo.getLoc().center();
> Vector v = new Vector(loc, l);
> double d = l.distance(loc);
> v.multiply(this.entity.stat(Attribute.MVT_SPD) / GameLoop.TPS / d);
> this.entity.teleport(loc.add(v));
> if (v.length() >= d)
> 	this.movingTo = this.movingTo.getNext();
> ```
> *__Exemple d'utilisation :__ Le déplacement des attaquants (simplifiée)*