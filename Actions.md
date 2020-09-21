# Le système des actions
## Présentation du système
Le __système des actions__ est un __système d'évènements__, déclenchés __suite à des actions__ qui se produisent.

Il est possible d'__enregistrer des écouteurs__ à ces actions à travers la classe utilitaire `Actions`. Pour enregistrer une méthode comme écouteur d'une action, elle doit se trouver dans __une classe qui implémente `ActionListener`__, doit __être annotée `@ActionHandler`__ et prendre exactement __un paramètre : L'action à écouter__. On peut alors transmettre une instance de la classe possédant l'écouteur à la méthode `Actions.registerListeners()`. Il est également possible de __supprimer un écouteur__ via `Actions.unregisterListeners()`.

Certaines actions *([`GameAction`](#gameaction))* se déclenchent de manière __globale__ *(tous les écouteurs enregistrés sont appelés)* tandis que d'autres *([`EntityAction`](#entityaction))* ne se déclenchent que pour la __partie des écouteurs concernée__ par l'action *(seuls les écouteurs de l'entité concernée par l'action sont appelés)*.

## Notre utilisation
### Les capacités
Nous utilisons les actions pour créer le __système de capacités__ des entités. En effet, la classe `Ability` implémente `ActionListener` et toutes les capacités sont __automatiques enregistrées__ comme écouteurs des actions.

> ```java
> public class BountyHuntingAbility extends Ability {
> 	public BountyHuntingAbility(Tier unlock, Tier.Specification tierSpecification) {
> 		super(unlock, tierSpecification);
> 	}
> 	
> 	@ActionHandler
> 	public void onEntityKillAction(EntityKillAction action) {
> 		action.getEntity().getLevel().earnCoins(action.getVictim().data().getStats().getReward());
> 	}
> }
> ```
> *__Exemple d'utilisation :__ La capacité de gagner de l'argent en tuant des ennemis (`BountyHuntingAbility`)*

### Les actions de la `GameLoop`
À chaque tour de la `GameLoop`, soit __tous les `ticks`__ *(1/10s)* de jeu, une action *([`GameTickAction`](#gametickaction))* est déclenchée. Certains éléments comme les __niveaux__ ou les __vagues__ ont besoin d'effectuer des actions en permanence *(faire apparaître la vague suivante dans le niveau, faire apparaître l'entité suivante dans la vague, etc...)* et implémentent donc `ActionListener` pour s'enregistrer comme écouteurs d'action. Cependant, ces cas d'utilisation sont __minoritaires__ par rapport aux capacités des entités.

## Liste des actions
[![Diagramme de classe des Actions](https://github.com/HelmDefense/HelmDefense/blob/wiki/img/Actions.png)](https://github.com/HelmDefense/HelmDefense/blob/wiki/img/Actions.png "Cliquer pour voir en pleine résolution")

Liste complète :
* [`Action`](#action) - Super action générale.
  * [`EntityAction`](#entityaction) - Super action pour les entités.
    * [`LivingEntityAction`](#livingentityaction) - Super action pour les entités vivantes.
      * [`LivingEntityDamagedAction`](#livingentitydamagedaction) - Déclenché lorsque l'entité vivante reçoit des dégâts.
      * [`LivingEntityDeathAction`](#livingentitydeathaction) - Déclenché lorsque l'entité vivante meurt.
    * [`ProjectileEntityAction`](#projectileentityaction) - Super action pour les projectiles.
      * [`ProjectileEntityShootAction`](#projetileentityshootaction) - Déclenché lorsqu'une entité tire le projectile.
      * [`ProjectileEntityAttackAction`](#projectileentityattackaction) - Déclenché lorsque le projectile d'une entité touche une autre entité.
      * [`ProjectileEntityFailAction`](#projectileentityfailaction) - Déclenché lorsque le projectile d'une entité touche un obstacle (bordure de map, etc...) ou arrive en bout de portée sans rien avoir touché.
    * [`EntitySpawnAction`](#entityspawnaction) - Déclenché juste après l'apparition de l'entité.
    * [`EntityMoveAction`](#entitymoveaction) - Déclenché au déplacement d'une entité.
    * [`EntityDirectAttackAction`](#entitydirectattackaction) - Déclenché lorsque l'entité inflige des dégâts de mêlée à une autre entité.
    * [`EntityKillAction`](#entitykillaction) - Déclenché lorsqu'une entité tue une autre entité.
  * [`GameAction`](#gameaction) - Super action pour les niveaux.
    * [`GameTickAction`](#gametickaction) - Déclenché à chaque tick (dixième de seconde) du jeu.
    * [`GameNewWaveAction`](#gamenewwaveaction) - Déclenché à chaque nouvelle vague.
    * [`GameWinAction`](#gamewinaction) - Déclenché à la victoire.
    * [`GameLooseAction`](#gamelooseaction) - Déclenché à la défaite.
    * [`GameAttackerPassedAction`](#gameattackerpassedaction) - Déclenché lorsqu'un attaquant arrive à la fin du niveau.

___
## Détail des actions
[Retour à la liste des actions](#liste-des-actions)

### `Action`
Super action générale.

**Méthode :**
* Aucune

[Retour à la liste des actions](#liste-des-actions)

#### `EntityAction`
Super action pour les entités.

**Méthode :**
* `Entity getEntity()` - Renvoie l'entité concernée par l'action.

[Retour à la liste des actions](#liste-des-actions)

##### `LivingEntityAction`
Super action pour les entités vivantes.

**Méthode :**
* `@Override LivingEntity getEntity()` - Renvoie l'entité vivante concernée par l'action.

[Retour à la liste des actions](#liste-des-actions)

###### `EntityDamagedAction`
Déclenché lorsque l'entité vivante reçoit des dégâts.

**Méthodes :**
* `Entity getAttacker()` - Renvoie l'entité qui a infligé les dégâts.
* `int getHpBefore()` - Renvoie la valeur des points de vie de l'entité **AVANT** de subir l'attaque.
* `int getDmg()` - Renvoie la valeur des dégâts infligés.

[Retour à la liste des actions](#liste-des-actions)

###### `EntityDeathAction`
Déclenché lorsque l'entité vivante meurt.

**Méthode :**
* `Entity getAttacker()` - Renvoie l'entité qui a tué l'entité.

[Retour à la liste des actions](#liste-des-actions)

##### `ProjectileEntityAction`
Super action pour les projectiles.

**Méthode :**
* `@Override Projectile getEntity()` - Renvoie le projectile concernée par l'action.

[Retour à la liste des actions](#liste-des-actions)

###### `ProjectileEntityShootAction`
Déclenché lorsqu'une entité tire le projectile.

**Méthode :**
* Aucune

[Retour à la liste des actions](#liste-des-actions)

###### `ProjectileEntityAttackAction`
Déclenché lorsque le projectile d'une entité touche une autre entité.

**Méthodes :**
* `Entity getVictim()` - Renvoie l'entité qui a reçu les dégâts.
* `int getHpBefore()` - Renvoie la valeur des points de vie de la victime **AVANT** de subir l'attaque.
* `int getDmg()` - Renvoie la valeur des dégâts infligés.

[Retour à la liste des actions](#liste-des-actions)

###### `ProjectileEntityFailAction`
Déclenché lorsque le projectile d'une entité touche un obstacle (bordure de map, etc...) ou arrive en bout de portée sans rien avoir touché.

**Méthode :**
* Aucune

[Retour à la liste des actions](#liste-des-actions)

##### `EntitySpawnAction`
Déclenché juste après l'apparition de l'entité.

**Méthode :**
* `Location getSpawn()` - Renvoie la [`Location`](Structures-de-données-des-coordonnées) d'apparition.

[Retour à la liste des actions](#liste-des-actions)

##### `EntityMoveAction`
Déclenché au déplacement d'une entité.

**Méthodes :**
* `Location getFrom()` - Renvoie la [`Location`](Structures-de-données-des-coordonnées) de départ.
* `Location getTo()` - Renvoie la [`Location`](Structures-de-données-des-coordonnées) d'arrivé.

[Retour à la liste des actions](#liste-des-actions)

##### `EntityDirectAttackAction`
Déclenché lorsque l'entité inflige des dégâts de mêlée à une autre entité.

*Note : Lors d'une attaque de zone, une action est déclenchée pour chaque ennemi touché.*

**Méthodes :**
* `Entity getVictim()` - Renvoie l'entité qui a reçu les dégâts.
* `int getHpBefore()` - Renvoie la valeur des points de vie de la victime **AVANT** de subir l'attaque.
* `int getDmg()` - Renvoie la valeur des dégâts infligés.

[Retour à la liste des actions](#liste-des-actions)

##### `EntityKillAction`
Déclenché lorsqu'une entité tue une autre entité.

**Méthode :**
* `Entity getVictim()` - Renvoie l'entité qui a été tuée.

[Retour à la liste des actions](#liste-des-actions)

#### `GameAction`
Super action pour les niveaux.

**Méthode :**
* `Level getLvl()` - Renvoie le niveau concernée par l'action.

[Retour à la liste des actions](#liste-des-actions)

##### `GameTickAction`
Déclenché à chaque tick (dixième de seconde) du jeu.

**Méthode :**
* `long getTicks()` - Renvoie le nombre de ticks depuis le début du niveau.

[Retour à la liste des actions](#liste-des-actions)

##### `GameNewWaveAction`
Déclenché à chaque nouvelle vague.

**Méthodes :**
* `Wave getOldWave()` - Renvoie la [`Wave`](Wave) qui vient de se terminer, ou `null` pour la première vague.
* `Wave getNewWave()` - Renvoie la [`Wave`](Wave) qui commence, ou `null` si celle qui vient de se terminer était la dernière vague.

[Retour à la liste des actions](#liste-des-actions)

##### `GameWinAction`
Déclenché à la victoire.

**Méthode :**
* Aucune

[Retour à la liste des actions](#liste-des-actions)

##### `GameLooseAction`
Déclenché à la défaite.

**Méthode :**
* Aucune

[Retour à la liste des actions](#liste-des-actions)

##### `GameAttackerPassedAction`
Déclenché lorsqu'un attaquant arrive à la fin du niveau.

**Méthode :**
* `LivingEntity getAttacker()` - Renvoie l'attaquant qui est passé.

[Retour à la liste des actions](#liste-des-actions)