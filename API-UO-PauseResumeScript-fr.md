# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Bascule la pause manuelle d’une exécution active en conservant son état.

## Syntaxe exacte

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## Paramètres

- `ScriptIndex` — ScriptIndex est obligatoire : indice actuel donné par GetScriptsList, à partir de 0, puis 1, 2… Ce n’est ni un serial, ni un chemin, ni le résultat de StartScript. Un indice négatif ou absent ne change rien.

## Retour

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

## Comportement

- Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.
- Bascule un indicateur manuel ; ne signifie pas toujours reprendre. La pause manuelle et celle de déconnexion sont indépendantes : basculer la première ne lève pas la seconde. L’état 2 n’en précise pas la cause. Un script qui se met lui-même en pause ne peut plus atteindre sa reprise : utiliser IDE, gestionnaire ou un autre script.

### Fonctions internes : de l’appel au résultat

Il s’agit de méthodes C# réelles. FindNamedRun/FindFileRun sont des fonctions Basic ordinaires, entièrement définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Le répartiteur convertit l’indice en Integer et le nom en String, appelle le pont puis renvoie Unit.

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

Le pont transmet l’action au gestionnaire d’exécution de cette session.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PauseResumeScript`.

#### 3. PauseResumeScript

Bascule un indicateur manuel ; ne signifie pas toujours reprendre. La pause manuelle et celle de déconnexion sont indépendantes : basculer la première ne lève pas la seconde. L’état 2 n’en précise pas la cause. Un script qui se met lui-même en pause ne peut plus atteindre sa reprise : utiliser IDE, gestionnaire ou un autre script.

Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause change ManualPaused sous verrou ; UpdateGate libère l’exécution seulement si aucune des deux pauses n’est active.

Bascule un indicateur manuel ; ne signifie pas toujours reprendre. La pause manuelle et celle de déconnexion sont indépendantes : basculer la première ne lève pas la seconde. L’état 2 n’en précise pas la cause. Un script qui se met lui-même en pause ne peut plus atteindre sa reprise : utiliser IDE, gestionnaire ou un autre script.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `ToggleManualPause`.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.


## Exemples

### Basculer par nom

```vb
# Basculer par nom
#
# Bascule la pause manuelle d’une exécution active en conservant son état.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # MineOre est un exemple de nom actif. FindNamedRun renvoie le premier indice correspondant ou
    # -1. Appeler depuis un autre contrôleur ; répéter bascule à nouveau la pause manuelle.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre est un exemple de nom actif. FindNamedRun renvoie le premier indice correspondant ou -1. Appeler depuis un autre contrôleur ; répéter bascule à nouveau la pause manuelle.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Suspendre une exécution en cours

```vb
# Suspendre une exécution en cours
#
# Bascule la pause manuelle d’une exécution active en conservant son état.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # La condition = 1 limite l’action aux exécutions en cours. L’état 2 ne commande pas une reprise
    # manuelle : une déconnexion peut en être la cause.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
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

- La condition = 1 limite l’action aux exécutions en cours. L’état 2 ne commande pas une reprise manuelle : une déconnexion peut en être la cause.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Choisir par fichier source

```vb
# Choisir par fichier source
#
# Bascule la pause manuelle d’une exécution active en conservant son état.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # Remplacer le chemin absolu. FindFileRun ignore la casse et choisit la première exécution du
    # fichier ; plusieurs procédures peuvent en provenir.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- Remplacer le chemin absolu. FindFileRun ignore la casse et choisit la première exécution du fichier ; plusieurs procédures peuvent en provenir.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
