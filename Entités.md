# La hiérarchie des entités
## Présentation générale
Les __entités__ *(représentées par la classe abstraite [`Entity`](https://github.com/HelmDefense/HelmDefense/blob/master/src/fr/helmdefense/model/entities/Entity.java))* sont tous les éléments qui peuvent __se tenir sur le terrain__ et __interagir__ avec. Cet ensemble est découpé en __deux sous-parties__ : les __entités vivantes__ *([`LivingEntity`](https://github.com/HelmDefense/HelmDefense/blob/master/src/fr/helmdefense/model/entities/living/LivingEntity.java))* et les __projectiles__ *([`Projectile`](https://github.com/HelmDefense/HelmDefense/blob/master/src/fr/helmdefense/model/entities/projectile/Projectile.java))*. Pour représenter l'ensemble des entités, nous avons décidé de __ne pas__ avoir un ensemble de classes héritant des classes que nous avons actuellement, mais plutôt de donner __un type d'entité__ *([`EntityType`](https://github.com/HelmDefense/HelmDefense/blob/master/src/fr/helmdefense/model/entities/EntityType.java))* en __attribut__ de ces classes. Ainsi, un simple [[Guerrier Humain]] et [[Saroumane]] sont deux entités de type `LivingEntity` ayant simplement de __différent à la création leur type d'entité__. Ces types d'entités sont __subdivisés__ en deux sous-types : les __types d'entités vivantes__ *([`LivingEntityType`](https://github.com/HelmDefense/HelmDefense/blob/master/src/fr/helmdefense/model/entities/living/LivingEntityType.java))* et les __types de projectiles__ *([`ProjectileType`](https://github.com/HelmDefense/HelmDefense/blob/master/src/fr/helmdefense/model/entities/projectile/ProjectileType.java))*. Ce sont des __énumérations__ qui regroupent les __caractéristiques__ des entités de leur type.

## `Entity`
### Présentation
Cette classe est __la base__ de tout ce qui concerne les entités. Elle possède __énormément d'attributs__ que ses enfants peuvent __exploiter__, allant du plus général *(le type d'entité)* au plus particulier *(liste de modificateurs d'attribut)*, dans le but de __simplifier au maximum__ la définition de __sous-classes__ ajoutant des caractéristiques.

### `EntityType`
Cette __interface__ est implémentée par les deux __énumérations de type d'entités__, et apporte des accesseurs et des mutateurs sur les __données associées__, ainsi que des méthodes statiques permettant la __récupération d'un type à partir d'une donnée__.

## Les classes concrètes `LivingEntity` et `Projectile`
Ces deux classes __héritent__ donc de `Entity` et profitent de sa complétude *(`Location`, `Hitbox`, `AttributeModifier`, `Level`, etc...)* pour __apporter leurs caractéristiques__ le plus simplement possible.

### `LivingEntity`
#### Présentation
L'idée derrière cette classe est d'apporter un __notion de points de vie__, et la __possibilité de mourir__ *(bien que la notion d'existence soit déjà gérée par la classe `Entity` étant donné que les projectiles peuvent aussi disparaitre)*. Elle possède également une __notion de bouclier__, qui peut encaisser des dégâts ou être ignoré. Les entités vivantes peuvent enfin avoir __plusieurs "états"__ matérialisés par leurs `flags`.

#### `DamageCause`
Il existe également à travers l'une des méthodes de cette classe une __notion de `DamageCause`__ *(celle de `Damageable` étant déjà représentée par la classe `LivingEntity` elle-même)* qui sont simplement les __entités__ et les __causes externes__, dont deux sont définies dans cette classe.

Excepté la classe `Entity`, toutes ces sources de dégâts sont des __singletons__. On ne peut donc pas les __instancier__ et leur instance se récupère via la __méthode statique `getInstance()`__.

##### `Entity` *(`DamageCause`)*
La classe `Entity` implémente l'interface `DamageCause`, étant donné que __toutes les entités peuvent attaquer__ *(certaines n'infligent aucun dégât, mais peuvent tout de même attaquer et déclencher leurs capacités d'attaque, comme la [[Tour du Mordor|Les Deux Tours]])*.

##### `TickDamageCause`
Cette classe est définie dans `LivingEntity` et est un singleton. En effet, il n'existe qu'__une seule instance capable d'attaquer__, infligeant des __dégâts fixes__. Ceci est plus à __but informatif__ pour la victime *(elle peut savoir si les dégâts qu'elle a subit sont des dégâts directs ou des dégâts de feu ou de poison par exemple)*.

##### `DispawnDamageCause`
Cette classe est très __similaire__ à `TickDamageCause`. Définie également dans `LivingEntity` et comme singleton, elle dénote les __dégâts *(mortels)* découlant de la disparition d'une entité__ *(lorsque le niveau est arrêté ou que l'unité est vendue par exemple)*. L'attaque de son unique instance __ignore le bouclier__ de sa cible et inflige autant de dégât qu'elle a de vie, tuant ainsi à __100% de chance__.

##### `EndDamageCause`
Cette classe *(similaire aux deux précédente)* est définie dans `Level` et représente les __dégâts__ dus au fait que l'unité __[[attaquante|Attaquant]] a atteint la fin du niveau__ et doit ainsi disparaître. Tout comme la `DispawnDamageCause`, son attaque est __mortelle à 100%__.

#### `LivingEntityType`
##### Présentation
Cette énumération *(qui implémente `EntityType`)* liste toutes les __entités vivantes__ de notre jeu. Chaque type d'entité possède un __camp__ *(`EntitySide`)* et un __sous-type__ *(`SubType`, défini dans l'énumération)*. De plus, ils ont des __données qui sont chargées__ depuis le fichier `game_data/entities.yml` dans la méthode `YAMLLoader.loadEntityData();`

##### `EntitySide`
Cette énumération est très simple, et ne contient que __deux valeurs__ : [__`ATTACKER`__](Attaquant) & [__`DEFENDER`__](Défenseur). Ces valeurs déterminent la __nature première__ d'une entité, et la méthode `isEnemy()` va les comparer *(deux unités de camp différents sont ennemies, sinon alliées)*.

##### `SubType` *(`LivingEntityType`)*
Ce sont les __sous-types possibles__ pour les entités vivantes. Ces valeurs déterminent le __caractère__ de l'entité, et son __rôle__. Les valeurs sont : __`CLASSIC`__ *(entités lambda)*, __`SPECIAL`__ *(entité particulières comme les portes)*, [__`HERO`__](Héros) & [__`BOSS`__](Boss).

#### Les entités vivantes spéciales
Il existe __deux sous-classes__ qui héritent de `LivingEntity` : `Hero` & `Door`. Ces classes sont __particulières__ car elles apportent des __comportements supplémentaires__ à ces deux entités.

##### `Hero`
Les __[[héros]]__ sont définis à travers cette classe, qui gère la __notion d'amélioration__ des statistiques, d'utilisation de __pouvoir spécial__, et de __réapparition__ au bout d'un certain temps après la mort.

##### `Door`
Les __portes__ ont de particulier leur capacité à __bloquer physiquement__ leur ennemis ainsi que d'avoir des __points de vie au cas par cas__.

### `Projectile`
#### Présentation
Cette classe représente les __projectiles__, de manière globale. Ils sont définis avec un __type__, une __source__ `LivingEntity`, une `Location` __cible__, une __vitesse__ et éventuellement un __angle de déviation__.

#### `ProjectileType`
Ce sont les différents __types de projectiles__ qui existent. Mis à part leur données, les types sont __complètement vierges__ et leur réelle spécification __dépend de leur source__.

## La hiérarchie en image
Voici le __diagramme de classe__ correspondant à cette __hiérarchie complète__ :
 [![Hiérarchie des entités](https://github.com/HelmDefense/HelmDefense/blob/wiki/img/Entities.png)](https://github.com/HelmDefense/HelmDefense/blob/wiki/img/Entities.png "Cliquer pour voir en pleine résolution")