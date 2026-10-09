# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Arrête toutes les exécutions Basic de la session, y compris le script appelant.

## Syntaxe exacte

```text
UO.StopAllScripts() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

## Comportement

- Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.
- Aucun argument. Annule les exécutions actives ou en pause, les lancements préparés et les redémarrages en attente. L’appelant est aussi annulé : sauvegarder les données nécessaires avant cet appel. Les autres profils et processus sont préservés.

### Fonctions internes : de l’appel au résultat

Il s’agit de méthodes C# réelles. FindNamedRun/FindFileRun sont des fonctions Basic ordinaires, entièrement définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Le répartiteur convertit l’indice en Integer et le nom en String, appelle le pont puis renvoie Unit.

Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément : 0 absent, 1 en cours, 2 en pause.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

Le pont transmet l’action au gestionnaire d’exécution de cette session.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `StopAllScripts`.

#### 3. StopAll

Aucun argument. Annule les exécutions actives ou en pause, les lancements préparés et les redémarrages en attente. L’appelant est aussi annulé : sauvegarder les données nécessaires avant cet appel. Les autres profils et processus sont préservés.

Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") annule les exécutions et lancements préparés sans Disconnect réseau.

Aucun argument. Annule les exécutions actives ou en pause, les lancements préparés et les redémarrages en attente. L’appelant est aussi annulé : sauvegarder les données nécessaires avant cet appel. Les autres profils et processus sont préservés.

Source du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `TerminateProcedures`.

Concerne uniquement les exécutions de cette session. Un onglet sans exécution n’est pas actif. L’arrêt ne supprime aucun fichier et ne déconnecte pas le serveur.


## Exemples

### Tout arrêter immédiatement

```vb
# Tout arrêter immédiatement
#
# Arrête toutes les exécutions Basic de la session, y compris le script appelant.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # Les parenthèses sont vides. Sauvegarder avant l’appel : le contrôleur sera aussi arrêté.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    UO.StopAllScripts()
END SUB
```

**Explication des paramètres et du déroulement:**

- Les parenthèses sont vides. Sauvegarder avant l’appel : le contrôleur sera aussi arrêté.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Arrêter à la mort du personnage

```vb
# Arrêter à la mort du personnage
#
# Arrête toutes les exécutions Basic de la session, y compris le script appelant.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # Connected vérifie l’entrée dans le monde, Dead la mort. Les deux conditions sont évaluées une
    # seule fois.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**Explication des paramètres et du déroulement:**

- Connected vérifie l’entrée dans le monde, Dead la mort. Les deux conditions sont évaluées une seule fois.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

### Arrêter après cinq secondes

```vb
# Arrêter après cinq secondes
#
# Arrête toutes les exécutions Basic de la session, y compris le script appelant.
#
# Unit : aucune valeur retournée ; ne pas comparer avec TRUE/1. Lire GetScriptState séparément :
# 0 absent, 1 en cours, 2 en pause.

SUB Main()
    # 5000 est la durée de Wait en millisecondes, pas un paramètre de StopAllScripts. Une pause du
    # contrôleur peut retarder l’action : ce n’est pas un minuteur indépendant.
    # Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas
    # atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible
    # avant chaque action, sans conserver un indice à travers Wait.

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**Explication des paramètres et du déroulement:**

- 5000 est la durée de Wait en millisecondes, pas un paramètre de StopAllScripts. Une pause du contrôleur peut retarder l’action : ce n’est pas un minuteur indépendant.
- Les indices changent quand une autre exécution se termine. Plusieurs appels ne sont pas atomiques. Les exemples supposent une liste stable pendant la sélection : rechercher la cible avant chaque action, sans conserver un indice à travers Wait.

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
