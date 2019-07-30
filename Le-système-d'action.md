Pour éviter la compilation à longueur de journée pendant la coupe (et croyez moi, c'est long sur une Beagle), il est utile que le maximum du comportement sont inscrit dans des fichiers de données.

C'est pourquoi le système d'action actuel a été mis en place !

# KOman ssa marcshe?

Tout d'abord, on distingue deux types d'action :
- Les **actions codées** ou **atomiques**, qu'on retrouve donc dans le code, elle implémentent en Python ou en C++ la classe **ActionPerformer**
- Les **groupes d'actions** _qui sont eux même des actions_, qui définissent l'agencement des actions (ordre d'éxécution...), ces derniers sont entièrement définis dans les fichiers d'action en XML que l'on verra ensuite.

## Les fichiers d'action

Ces fichiers servent à définir le comportement d'une ou plusieurs actions. Ils représentent une arborescence d'actions que notre petite usine à gaz va s'efforcer d'exécuter. Ils se situent actuellement dans le package **ai_description**.

On y retrouve plusieurs notions :
- Les inclusions d'autres fichiers
- Les paramètres et leur passation

Commençons par la base, prenons deux actions "simples" : **reach** et **wait**, qui servent respectivement à se déplacer et à attendre.

Pour attendre quelques secondes et avances, on aura le fichier suivant :
```xml
<?xml version="1.0"?>
<group points="3" type="ordered">
	<wait native="true" />
	<reach native="true">
		<arg name="x">100</arg>
		<arg name="y">100</arg>
		<arg name="angle">0</arg>
	</reach>
</group>
```

Premièrement, on note que l'élément racine du fichier est un élément `<group>`, c'est actuellement une obligation pour tous les fichiers d'action (même si le groupe ne comporte pas ou une seule action).

Il comporte deux attributs _facultatifs_ :
- `points` (par défaut à `0`) : c'est le nombre de points que rapporte le groupe une fois qu'il est _terminé_
- `type` (par défaut à `ordered`) : il donne le comportement du groupe, il existe trois :
  - `ordered` : les actions sont exécutées dans l'ordre jusqu'à ce qu'elles soient toutes finies, ou que l'une échoue
  - `unordered` : les actions sont faites dans le désordre, à chaque fois qu'une action se termine, l'action parmi les restantes ayant le plus gros ratio _gain/temps_ est lancée
  - `best` : à la différence des autres, seule l'action ayant le plus gros ratio _gain/temps_ est lancée, si elle échoue, une autre est lancée dans le même principe

Ensuite, nous avons deux éléments `reach` et `wait` qui correspondent à nos actions, ils ont tous deux l'attribut `native` à `true`, ce qui signifie que ces actions sont codées (voir *inclusions*). On peut également leur associer un nombre de `points` avec le même attribut que les groupes.

