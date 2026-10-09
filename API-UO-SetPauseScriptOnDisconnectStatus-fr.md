# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.

## Syntaxe exacte

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Paramètres

- `Value` — 0 s'éteint ; tout entier non nul inclut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SetPauseScriptOnDisconnectStatus définit _manager.PauseScriptsOnDisconnect = enabled != 0. Les scripts déjà en cours d'exécution ne reçoivent pas la commande PauseResumeScript ici.
- Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.

SetPauseScriptOnDisconnectStatus définit _manager.PauseScriptsOnDisconnect = enabled != 0. Les scripts déjà en cours d'exécution ne reçoivent pas la commande PauseResumeScript ici.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus définit _manager.PauseScriptsOnDisconnect = enabled != 0. Les scripts déjà en cours d'exécution ne reçoivent pas la commande PauseResumeScript ici.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetPauseScriptOnDisconnectStatus`.

Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.

    # Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.

### Option explicite

```vb
# Option explicite
#
# Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # SetPauseScriptOnDisconnectStatus définit _manager.PauseScriptsOnDisconnect = enabled != 0. Déjà
    # les scripts en cours d'exécution ne reçoivent pas la commande PauseResumeScript ici.

    # SetPauseScriptOnDisconnectStatus définit _manager.PauseScriptsOnDisconnect = enabled != 0. Les scripts déjà en cours d'exécution ne reçoivent pas la commande PauseResumeScript ici.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- SetPauseScriptOnDisconnectStatus définit _manager.PauseScriptsOnDisconnect = enabled != 0. Les scripts déjà en cours d'exécution ne reçoivent pas la commande PauseResumeScript ici.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie la règle selon laquelle les scripts doivent s'arrêter lorsque la connexion est perdue.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et n'est pas
    # confirme le traitement par le serveur.

    # Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode est passé comme argument distinct
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie le paramètre client. La valeur n'est pas le résultat d'un test de connexion et ne confirme pas le traitement par le serveur.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
