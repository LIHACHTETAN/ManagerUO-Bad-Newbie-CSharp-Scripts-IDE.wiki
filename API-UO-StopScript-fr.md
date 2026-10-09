# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande l’annulation d’une exécution active, même en pause. Sert à terminer cette exécution plutôt qu’à la reprendre ensuite.

## Syntaxe exacte

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## Paramètres

- `ScriptIndex` — ScriptIndex est obligatoire : indice actuel donné par GetScriptsList, à partir de 0, puis 1, 2… Ce n’est ni un serial, ni un chemin, ni le résultat de StartScript. Un indice négatif ou absent ne change rien.

## Retour

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

## Comportement

- Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.
- Annulation coopérative : réveille l’attente de pause et est vérifiée par le moteur. Les actions déjà envoyées au serveur ne sont pas annulées. L’exécution quitte immédiatement la liste active même si le nettoyage continue. Son ancien indice peut déjà désigner une autre exécution.

### Fonctions internes : de l’appel au résultat

Il s’agit de méthodes C# réelles. FindNamedRun/FindFileRun sont des fonctions Basic ordinaires, entièrement définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Le répartiteur convertit l’indice en Integer et le nom en String, appelle le pont puis renvoie Unit.

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. StopScript

Le pont transmet l’action au gestionnaire d’exécution de cette session.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `StopScript`.

#### 3. StopScript

Annulation coopérative : réveille l’attente de pause et est vérifiée par le moteur. Les actions déjà envoyées au serveur ne sont pas annulées. L’exécution quitte immédiatement la liste active même si le nettoyage continue. Son ancien indice peut déjà désigner une autre exécution.

Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `StopScript`.

#### 4. TryStop

TryStop demande l’annulation et ouvre PauseGate pour permettre la fin d’une exécution en pause.

Annulation coopérative : réveille l’attente de pause et est vérifiée par le moteur. Les actions déjà envoyées au serveur ne sont pas annulées. L’exécution quitte immédiatement la liste active même si le nettoyage continue. Son ancien indice peut déjà désigner une autre exécution.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `TryStop`.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.


## Exemples

### Arrêter une procédure

```vb
# Arrêter une procédure
#
# Demande l’annulation d’une exécution active, même en pause. Sert à terminer cette exécution
# plutôt qu’à la reprendre ensuite.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # MineOre désigne l’exécution. -1 n’est jamais transmis et l’ancien indice n’est plus utilisé
    # après StopScript.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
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

- MineOre désigne l’exécution. -1 n’est jamais transmis et l’ancien indice n’est plus utilisé après StopScript.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Annuler une exécution en pause

```vb
# Annuler une exécution en pause
#
# Demande l’annulation d’une exécution active, même en pause. Sert à terminer cette exécution
# plutôt qu’à la reprendre ensuite.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # L’état 2 sélectionne une pause. StopScript termine l’exécution sans la reprendre ; les autres
    # tâches continuent.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
        End If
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

- L’état 2 sélectionne une pause. StopScript termine l’exécution sans la reprendre ; les autres tâches continuent.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Arrêter selon le fichier

```vb
# Arrêter selon le fichier
#
# Demande l’annulation d’une exécution active, même en pause. Sert à terminer cette exécution
# plutôt qu’à la reprendre ensuite.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # Le chemin absolu sélectionne la première exécution active. Cela ne supprime pas le fichier et
    # n’arrête pas toutes ses procédures.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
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

- Le chemin absolu sélectionne la première exécution active. Cela ne supprime pas le fichier et n’arrête pas toutes ses procédures.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
