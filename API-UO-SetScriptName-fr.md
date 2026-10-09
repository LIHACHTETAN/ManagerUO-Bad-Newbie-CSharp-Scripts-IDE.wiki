# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie le nom affiché d’une exécution active pour la distinguer dans la liste et avec GetScriptName.

## Syntaxe exacte

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## Paramètres

- `ScriptIndex` — ScriptIndex est obligatoire : indice actuel donné par GetScriptsList, à partir de 0, puis 1, 2… Ce n’est ni un serial, ni un chemin, ni le résultat de StartScript. Un indice négatif ou absent ne change rien.
- `Value` — Value est obligatoire et converti en String. Espaces et chaîne vide sont acceptés. Il s’agit du libellé de l’exécution, sans renommer le fichier ni la procédure source.

## Retour

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

## Comportement

- Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.
- Seule l’exécution actuelle est renommée. Un nouveau lancement reprend le nom de la procédure. Fichier, source Sub, chemin et clé ne changent pas. Noms vides ou identiques autorisés ; vérifier le chemin pour les distinguer. Le texte paused ne déclenche aucune pause.

### Fonctions internes : de l’appel au résultat

Il s’agit de méthodes C# réelles. FindNamedRun/FindFileRun sont des fonctions Basic ordinaires, entièrement définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Le répartiteur convertit l’indice en Integer et le nom en String, appelle le pont puis renvoie Unit.

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

Le pont transmet l’action au gestionnaire d’exécution de cette session.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetScriptName`.

#### 3. SetScriptName

Seule l’exécution actuelle est renommée. Un nouveau lancement reprend le nom de la procédure. Fichier, source Sub, chemin et clé ne changent pas. Noms vides ou identiques autorisés ; vérifier le chemin pour les distinguer. Le texte paused ne déclenche aucune pause.

Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged avance la révision après renommage pour actualiser le libellé de l’interface.

Seule l’exécution actuelle est renommée. Un nouveau lancement reprend le nom de la procédure. Fichier, source Sub, chemin et clé ne changent pas. Noms vides ou identiques autorisés ; vérifier le chemin pour les distinguer. Le texte paused ne déclenche aucune pause.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `MarkRuntimeStateChanged`.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.


## Exemples

### Nommer une tâche

```vb
# Nommer une tâche
#
# Modifie le nom affiché d’une exécution active pour la distinguer dans la liste et avec
# GetScriptName.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # MineOre est recherché parmi les exécutions actives ; Mining est le nouveau nom. Les noms entre
    # guillemets sont modifiables.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Explication des paramètres et du déroulement:**

- MineOre est recherché parmi les exécutions actives ; Mining est le nouveau nom. Les noms entre guillemets sont modifiables.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Distinguer par fichier

```vb
# Distinguer par fichier
#
# Modifie le nom affiché d’une exécution active pour la distinguer dans la liste et avec
# GetScriptName.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # Remplacer wantedPath par son chemin absolu. Seule la première exécution est renommée ; le
    # fichier reste en place.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Explication des paramètres et du déroulement:**

- Remplacer wantedPath par son chemin absolu. Seule la première exécution est renommée ; le fichier reste en place.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Afficher l’état dans le nom

```vb
# Afficher l’état dans le nom
#
# Modifie le nom affiché d’une exécution active pour la distinguer dans la liste et avec
# GetScriptName.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # L’état 2 ajoute paused au nom. Ce libellé ponctuel ne suit pas automatiquement la reprise et
    # ne commande pas la pause.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Explication des paramètres et du déroulement:**

- L’état 2 ajoute paused au nom. Ce libellé ponctuel ne suit pas automatiquement la reprise et ne commande pas la pause.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
