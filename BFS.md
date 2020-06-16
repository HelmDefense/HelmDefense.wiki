# L'algorithme du BFS
## Explication de l'algorithme
### Son objectif
Dans un __graphe__, on peut utiliser __l'algorithme du BFS__ *(Breadth-First Search / Algorithme de Parcours en Largeur)* pour construire un __arbre couvrant__ tout le graphe en ayant pour chaque sommet __le chemin le plus direct__ vers le sommet de départ.

### Son principe
On choisi le __sommet de départ__ vers lequel "pointerons" tous les autres. On prend ensuite __chaque voisin__ et on les __visite__, puis les voisins des voisins, et ainsi de suite en __avançant par "couche"__ en notant à chaque fois __quel voisin nous a mené à qui__. Ensuite, pour chaque sommet du graphe, il suffit de __suivre les voisins__ dans le __sens inverse__ pour obtenir le chemin le __plus court__ vers le sommet de départ.

> [![Algorithme de parcours en largeur](https://upload.wikimedia.org/wikipedia/commons/4/46/Animated_BFS.gif)](https://fr.wikipedia.org/wiki/Algorithme_de_parcours_en_largeur "Cliquer pour accéder à la page Wikipédia")
> 
> *Explication du principe de l'algorithme en image*

## Notre utilisation
### Pourquoi utiliser cet algorithme ?
Nous avons utilisé le __BFS__ pour calculer, depuis n'importe quelle __position sur les chemins__ de notre plateau de jeu, le __trajet le plus court__ pour atteindre l'__arrivée__. Cela est utilisé par les __attaquants__ possédant la capacité `MoveToEndAbility` *(actuellement tous)*.

### L'implémentation
Il est assez __simple__ de faire "tourner" cet algorithme __à la main__ mais la mise en place dans le __code__ est __légèrement plus délicate__. Cela utilise un __concept de "file"__ *("Queue" en anglais)*.

#### Pseudo-code
La __logique__ derrière cet algorithme correspond, en __pseudo code__, à :
```
Procédure calculerBFS(graphe : Graphe, départ : Sommet)
	Construire une file f
	Marquer départ
	Enfiler départ dans f
	
	TantQue f n'est pas vide Faire
		Défiler dans f et appeler le sommet obtenu s
		TantQue s a un voisin non marqué dans graphe Faire
			Appeler t le voisin obtenu
			Marquer t
			Enfiler t
			Enregistrer que t vient de s
		Fin TantQue
	Fin TantQue
Fin Procédure
```

#### Java
Notre __implémentation en Java__ utilise une `List<Cell>` plutôt qu'une `Queue<Cell>` car cela nous a paru __plus simple__ et totalement __équivalant__ en terme de résultat final. Nous avons une classe `Cell` qui matérialise __un sommet de graphe__ ayant un état *(marqué ou non)* et pouvant mémoriser son suivant *(dans l'ordre de lecture, donc son prédécesseur dans l'ordre de construction)*. Cette méthode fait parti d'un objet `Graphe` qui possède __un départ fixe__ et chaque sommet connait son graphe, ce qui leur permet de __donner la liste de leurs voisins__.

L'algorithme :
```java
public void bfs() {
	// On réinitialise le graphe au cas où des opérations aient déjà été effectuées.
	// Cela équivaut à réinitialiser le marquage de tous les sommets et de supprimer leur "suivant"
	this.reset();
	// On construit notre file avec une liste dans laquelle on ajoutera toujours à la fin et on récupèrera au début
	List<Cell> queue = new ArrayList<Cell>();
	Cell c, d;
	this.start.setMarked(true);
	queue.add(this.start); // Enfiler
	
	while (! queue.isEmpty()) {
		c = queue.remove(0); // Défiler
		while ((d = c.getUnmarkedNeighbor()) != null) {
			d.setMarked(true);
			d.setNext(c);
			queue.add(d); // Enfiler
		}
	}
}
```

La subtilité réside dans le fait de __récupérer les voisins non marqués__ tant qu'il y en a. Nous avons donc opté pour une méthode `getUnmarkedNeighbor()` dans la classe `Cell` qui permet d'__obtenir un voisin non marqué__ *(de manière arbitraire)*, ou `null` si il n'y en a pas. Voici la méthode :
```java
public Cell getUnmarkedNeighbor() {
	Cell c;
	for (Dir d : Dir.list(this.paths)) // On récupère les directions dans lesquelles la cellule a un chemin
		if ((c = this.graph.getCellAt(d.n(this.loc))) != null && ! c.isMarked()) // On récupère et vérifie le voisin
			return c;
	return null;
}
```