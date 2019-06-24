Cette page présente les différentes librairies qui ont été développées pour faciliter le développement.

# xml_class_parser
Ce package permet à l'aide de décorateurs Python de parser des fichiers XML dans une classe.

## Maintenance et alternatives
Le code de ce module étant relativement chaostique, il est conseillé de ne pas modifier le contenu sans relancer les **tests unitaires** fournis avec.

En revanche, ces tests ne couvrent pas toutes les possibilités et il serait judicieux d'en implémenter d'autres avant d'ajouter de nouvelles fonctions.

Une alternative plus fiable pour lire des données facilement depuis _plusieurs languages_ serait **[Protocol Buffer](https://developers.google.com/protocol-buffers/)**, mais les données devront être entrées par un programme ou éditeur spécifique, étant donné que le format de donnée des fichier n'est pas lisible humainement.

# args_lib

Petite librairie en _C++_ et _Python 3_ permettant de gérer un dictionnaire d'arguments de différents types destinés à être envoyée par message ROS.

Les valeurs sont gérées en _string_ en interne et les classes _Argumentable_ permettent de récupérer et/ou des valeurs numériques si besoin est.

Pour envoyer une liste d'argument dans un message ros, il faut déclarer dans un message un tableau d'argument :
```msg
args_lib/Argument[] args
```

Puis on peut récupérer ou placer les valeurs dans le message à l'aide des fonctions fournies.

## Exemple en C++
```cpp
// Récupération des arguments
Argumentable a;
a.fromList(msg.args);

// Récupération des valeurs individuelles
if (a.has("name") && a.hasDouble("taille")) {
	a.getDouble("taille");
	a.getString("name");
}

a.getLong("age", 18); // avec valeur par défaut

// Modification des valeurs
a.setDouble("taille", 17.5);

// Application au message
msg.args = a.toList();
```

## Exemple en Python
En python, le cast et la vérification des types se fait par la passation du type directement (par défaut: `str`).

```python
# Récupération des arguments
a = Argumentable().from_list(msg.args)

# Récupération des valeurs individuelles
if a.has("name") and a.has("taille", float)):
	a.get("taille", float)
	a.get("name") # str implicite
}

a.get("age", int, 18) # avec valeur par défaut

# Modification des valeurs
a.set("taille", 17.5)

# Application au message
msg.args = a.to_list()
```