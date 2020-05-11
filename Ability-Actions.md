# Les actions des capacités
Ce sont des actions qui peuvent être utilisées dans les capacités.
Liste complète :
* [`Action`](#action) - Super action générale.
  * [`EntityAction`](#entityaction) - Super action pour les entités.
    * [`EntitySpawnAction`](#entityspawnaction) - Déclenché juste après l'apparition de l'entité.
    * [`EntityMoveAction`](#entitymoveaction) - Déclenché au déplacement d'une entité.
    * [`EntityDirectAttackAction`](#entitydirectattackaction) - Déclenché lorsque l'entité inflige des dégâts de mêlée à une autre entité.
    * [`EntityShootAction`](#entityshootaction) - Déclenché lorsque l'entité tire un projectile.
    * [`EntityProjectileAttackAction`](#entityprojectileattackaction) - Déclenché lorsque le projectile d'une entité touche une autre entité.
    * [`EntityProjectileFailAction`](#entityprojectilefailaction) - Déclenché lorsque le projectile d'une entité touche un obstacle (bordure de map, etc...) ou arrive en bout de portée sans rien avoir touché.
    * [`EntityKillAction`](#entitykillaction) - Déclenché lorsqu'une entité tue une autre entité.
    * [`EntityDamagedAction`](#entitydamagedaction) - Déclenché lorsqu'une entité reçoit des dégâts.
    * [`EntityDeathAction`](#entitydeathaction) - Déclenché lorsqu'une entité meurt.
  * [`GameAction`](#gameaction) - Super action pour les niveaux.
    * [`GameTickAction`](#gametickaction) - Déclenché à chaque tick (dixième de seconde) du jeu.
    * [`GameNewWaveAction`](#gamenewwaveaction) - Déclenché à chaque nouvelle vague.

***
## Détail des actions
[Retour à la liste des actions](#les-actions-des-capacités)

### `Action`
Super action générale.

**Méthode :**
* Aucune

[Retour à la liste des actions](#les-actions-des-capacités)

#### `EntityAction`
Super action pour les entités.

**Méthode :**
* `Entity getEntity()` - Renvoie l'entité concernée par l'action.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntitySpawnAction`
Déclenché juste après l'apparition de l'entité.

**Méthode :**
* `Location getSpawn()` - Renvoie la [`Location`](Location) d'apparition.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityMoveAction`
Déclenché au déplacement d'une entité.

**Méthodes :**
* `Location getFrom()` - Renvoie la [`Location`](Location) de départ.
* `Location getTo()` - Renvoie la [`Location`](Location) d'arrivé.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityDirectAttackAction`
Déclenché lorsque l'entité inflige des dégâts de mêlée à une autre entité.

*Note : Lors d'une attaque de zone, une action est déclenchée pour chaque ennemi touché.*

**Méthodes :**
* `Entity getVictim()` - Renvoie l'entité qui a reçu les dégâts.
* `int getHpBefore()` - Renvoie la valeur des points de vie de la victime **AVANT** de subir l'attaque.
* `int getDmg()` - Renvoie la valeur des dégâts infligés.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityShootAction`
Déclenché lorsque l'entité tire un projectile.

**Méthode :**
* `Projectile getProj()` - Renvoie le projectile tiré.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityProjectileAttackAction`
Déclenché lorsque le projectile d'une entité touche une autre entité.

**Méthodes :**
* `Entity getVictim()` - Renvoie l'entité qui a reçu les dégâts.
* `Projectile getProj()` - Renvoie le projectile ayant infligé les dégâts.
* `int getHpBefore()` - Renvoie la valeur des points de vie de la victime **AVANT** de subir l'attaque.
* `int getDmg()` - Renvoie la valeur des dégâts infligés.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityProjectileFailAction`
Déclenché lorsque le projectile d'une entité touche un obstacle (bordure de map, etc...) ou arrive en bout de portée sans rien avoir touché.

**Méthode :**
* `Projectile getProj()` - Renvoie le projectile qui a manqué sa cible.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityKillAction`
Déclenché lorsqu'une entité tue une autre entité.

**Méthode :**
* `Entity getVictim()` - Renvoie l'entité qui a été tuée.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityDamagedAction`
Déclenché lorsqu'une entité reçoit des dégâts.

**Méthodes :**
* `Entity getAttacker()` - Renvoie l'entité qui a infligé les dégâts.
* `int getHpBefore()` - Renvoie la valeur des points de vie de l'entité **AVANT** de subir l'attaque.
* `int getDmg()` - Renvoie la valeur des dégâts infligés.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `EntityDeathAction`
Déclenché lorsqu'une entité meurt.

**Méthode :**
* `Entity getAttacker()` - Renvoie l'entité qui a tué l'entité.

[Retour à la liste des actions](#les-actions-des-capacités)

#### `GameAction`
Super action pour les niveaux.

**Méthode :**
* `Level getLvl()` - Renvoie le niveau concernée par l'action.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `GameTickAction`
Déclenché à chaque tick (dixième de seconde) du jeu.

**Méthode :**
* `long getTicks()` - Renvoie le nombre de ticks depuis le début du niveau.

[Retour à la liste des actions](#les-actions-des-capacités)

##### `GameNewWaveAction`
Déclenché à chaque nouvelle vague.

**Méthodes :**
* `Wave getOldWave()` - Renvoie la [`Wave`](Wave) qui vient de se terminer, ou `null` pour la première vague.
* `Wave getNewWave()` - Renvoie la [`Wave`](Wave) qui commence.

[Retour à la liste des actions](#les-actions-des-capacités)