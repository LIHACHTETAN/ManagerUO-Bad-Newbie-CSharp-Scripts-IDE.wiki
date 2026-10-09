# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le menu d'aide du serveur.

## Syntaxe exacte

```text
UO.HelpRequest() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteClientApiCompatibility appelle HelpRequest, qui transmet GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande le menu d'aide du serveur.

ExecuteClientApiCompatibility appelle HelpRequest, qui transmet GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility appelle HelpRequest, qui transmet GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `HelpRequest`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande le menu d'aide du serveur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande le menu d'aide du serveur.

    # Demande le menu d'aide du serveur.
    UO.HelpRequest()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande le menu d'aide du serveur.

### Option explicite

```vb
# Option explicite
#
# Demande le menu d'aide du serveur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteClientApiCompatibility appelle HelpRequest, qui transmet via Invoke
    # GameActions.RequestHelp. Le contenu du menu est déterminé par le serveur.

    # ExecuteClientApiCompatibility appelle HelpRequest, qui transmet GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility appelle HelpRequest, qui transmet GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande le menu d'aide du serveur.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
