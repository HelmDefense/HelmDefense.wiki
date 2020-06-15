# La gestion des exceptions `YAMLException`
## Quel est le sens de cette exception ?
Cette exception est levée lorsqu'__une erreur intervient sur de la lecture ou de l'écriture__ de données avec la librairie __`SnakeYAML`__. Elle signifie que quelque chose ne s'est __pas passé comme prévu__ et que soit des données n'ont __pas été correctement chargées__, soit __pas correctement sauvegardées__. Dans les deux cas il s'agit d'une __exception fatale__.

## Quand est-ce que cette exception est susceptible de survenir ?
### Modification du JAR
Actuellement, les données des entités et des niveaux étant stockées __directement à l'intérieur__ de l'archive JAR, tant que l'utilisateur __n'a pas modifié__ les données à la main il n'est normalement pas possible qu'elle soit levée à ce moment là.

### Emplacement de sauvegarde
En revanche, si l'__accès au dossier "home"__ de l'utilisateur n'est pas possible pour une raison X ou Y, lors de la __sauvegarde__ ou le __chargement des options__ cette exception peut arriver.

### Mauvaise syntaxe ou données erronées
Enfin, il est possible *(si vous avez essayé de modifier le JAR, et notamment les données des entités)* que ces dernières soit __erronées__ et __devenues illisibles__, ce qui déclenche cette exception.

## Que faut-il faire si on rencontre cette exception ?
### Vérification manuelle
Comme expliqué plus haut, il n'est __normalement pas possible__ d'avoir cette exception si vous n'avez pas __édité le JAR__. Si c'est le cas, __téléchargez une version propre__. Sinon, ou si le problème persiste, essayez de __vérifier les droits d'accès__ sur votre dossier `/Users/<username/` sur *Linux* et *MacOS* et `C:\Users\<username>\` sur *Windows*.

### Dans le code
Il n'y a actuellement __aucune fonctionnalité__ dans le code qui analyseraient __pourquoi__ l'exception a été levée, mais il serait envisageable de concevoir un système qui __demande automatiquement à l'utilisateur de sélectionner un autre emplacement__ de sauvegarde *(le principal problème est qu'il faudrait se souvenir de cet emplacement, et donc le stocker, mais où puisqu'on ne peut pas le stocker à l'emplacement justement...)*.

## Exemples
Voici __quelques exemples__ extraits des classes du package `fr.helmdefense.yaml`.

> ```java
> private static void loadOptions() {
> 	File options = new File(YAMLWriter.STORAGE, YAML.DATA_FOLDER + "/options.yml");
> 	if (! options.exists()) {
> 		try {
> 			YAMLWriter.saveDefaultOptions();
> 		} catch (IOException e) {
> 			throw new YAMLException("Failed to save default options", e);
> 		}
> 		loadedOptions = YAMLLoader.load(YAML.DATA_FOLDER + "/options.yml");
> 	}
> 	else {
> 		loadedOptions = YAMLLoader.loadAbsolute(options.getAbsolutePath());
> 	}
> }
> ```
> *__Exemple d'utilisation :__ Le chargement des options depuis la classe `YAMLLoader`*

> ```java
> public static YAMLData loadAbsolute(String file) {
> 	try {
> 		return new YAMLData(YAML.get().load(new FileReader(file)));
> 	} catch (FileNotFoundException e) {
> 		throw new YAMLException("Cannot load file \"" + file + "\"", e);
> 	}
> }
> ```
> *__Exemple d'utilisation :__ Le chargement d'un fichier `yml` depuis la classe `YAMLLoader`*

> ```java
> try {
> 	FileWriter writer = new FileWriter(STORAGE + "/" + YAML.DATA_FOLDER + "/options.yml");
> 	YAML.get().dump(data, writer);
> } catch (IOException e) {
> 	throw new YAMLException("Failed to save options in file \"" + STORAGE + "/" + YAML.DATA_FOLDER + "/options.yml\"", e);
> }
> ```
> *__Exemple d'utilisation :__ La sauvegarde du fichier `options.yml` depuis la classe `YAMLWriter` (simplifiée)*

> ```java
> public int getInt(String path, int def) {
> 	Object obj = this.get(path);
> 	try {
> 		return obj == null ? def : ((Number) obj).intValue();
> 	} catch (ClassCastException e) {
> 		throw new YAMLException("Cannot return data in specified format!", e);
> 	}
> }
> ```
> *__Exemple d'utilisation :__ La récupération d'un entier depuis un ensemble de données `yml` depuis la classe `YAMLData`*

## Notes complémentaires
Nous pouvons noter dans la classe `YAMLLoader` (principalement) d'__autres cas de gestion d'exceptions__, mais d'exceptions "classiques" *(`IllegalArgumentException`, `IndexOutOfBoundsException`, etc...)*, que je tenais tout de même __à souligner__. En voici un exemple :
> ```java
> private static List<Object> abilitiesParams(List<?> data) {
> 	List<Object> list = new ArrayList<Object>(data);
> 	
> 	try {
> 		list.set(0, Tier.valueOf(list.get(0).toString().toUpperCase()));
> 	} catch (IllegalArgumentException | IndexOutOfBoundsException e) {
> 		list.add(0, Tier.DEFAULT);
> 	}
> 	
> 	try {
> 		list.set(1, Tier.Specification.valueOf(list.get(1).toString().toUpperCase()));
> 	} catch (IllegalArgumentException | IndexOutOfBoundsException e) {
> 		list.add(1, Tier.Specification.DEFAULT);
> 	}
> 	
> 	return list;
> }
> ```
> *__Exemple d'utilisation :__ L'analyse des paramètres pour les capacités *(afin de rendre le tier facultatif dans le `game_data/entities.yml`)* depuis la classe `YAMLLoader`*