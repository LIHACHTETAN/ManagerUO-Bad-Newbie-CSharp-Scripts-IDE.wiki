# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le menu des tâches du serveur.

## Syntaxe exacte

```text
UO.QuestRequest() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- QuestRequest transmet GameActions.RequestQuestMenu(_world) au flux de jeu. L'équipe ne lit ni ne crée de tâches.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande le menu des tâches du serveur.

QuestRequest transmet GameActions.RequestQuestMenu(_world) au flux de jeu. L'équipe ne lit ni ne crée de tâches.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest transmet GameActions.RequestQuestMenu(_world) au flux de jeu. L'équipe ne lit ni ne crée de tâches.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `QuestRequest`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande le menu des tâches du serveur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande le menu des tâches du serveur.

    # Demande le menu des tâches du serveur.
    UO.QuestRequest()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande le menu des tâches du serveur.

### Option explicite

```vb
# Option explicite
#
# Demande le menu des tâches du serveur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # QuestRequest transmet GameActions.RequestQuestMenu(_world) au flux de jeu. L'équipe ne lit pas
    # et ne crée pas de tâches.

    # QuestRequest transmet GameActions.RequestQuestMenu(_world) au flux de jeu. L'équipe ne lit ni ne crée de tâches.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- QuestRequest transmet GameActions.RequestQuestMenu(_world) au flux de jeu. L'équipe ne lit ni ne crée de tâches.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande le menu des tâches du serveur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
