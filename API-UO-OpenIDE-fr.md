# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ouvre l'éditeur graphique Basic IDE.

## Syntaxe exacte

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## Paramètres

- `filePath` — Chemin facultatif. Vide/espace : ouvrez l'éditeur sans sélectionner de fichier ; le relatif est résolu à partir de _manager.AutoloadPath, l'absolu est conservé.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.OpenIDE prépare requested path, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.
- L'éditeur est une fenêtre graphique et non une application externe Launch. La lecture/affichage du fichier dépend de l'existence du chemin et de la logique de l'éditeur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. OpenIDE

Ouvre l'éditeur graphique Basic IDE.

Bridge.OpenIDE prépare requested path, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE prépare requested path, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `OpenIDE`.

L'éditeur est une fenêtre graphique et non une application externe Launch. La lecture/affichage du fichier dépend de l'existence du chemin et de la logique de l'éditeur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Ouvre l'éditeur graphique Basic IDE.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ouvre l'éditeur graphique Basic IDE.

    # Ouvre l'éditeur graphique Basic IDE.
    UO.OpenIDE()
End Sub
```

**Explication des paramètres et du déroulement:**

- Ouvre l'éditeur graphique Basic IDE.

### Option explicite

```vb
# Option explicite
#
# Ouvre l'éditeur graphique Basic IDE.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.OpenIDE prépare requested path, puis Invoke appelle
    # YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

    # Bridge.OpenIDE prépare requested path, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.
    UO.OpenIDE("Example.bas")
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.OpenIDE prépare requested path, puis Invoke appelle YokoScriptEditorGump.Open(_world,requested). Le script du fichier n'est pas exécuté par la commande OpenIDE.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Ouvre l'éditeur graphique Basic IDE.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # L'éditeur est une fenêtre graphique et non une application externe Launch. La lecture/affichage d'un fichier dépend de
    # existence d'un chemin et d'une logique d'éditeur.

    # L'éditeur est une fenêtre graphique et non une application externe Launch. La lecture/affichage du fichier dépend de l'existence du chemin et de la logique de l'éditeur.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**Explication des paramètres et du déroulement:**

- L'éditeur est une fenêtre graphique et non une application externe Launch. La lecture/affichage du fichier dépend de l'existence du chemin et de la logique de l'éditeur.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
