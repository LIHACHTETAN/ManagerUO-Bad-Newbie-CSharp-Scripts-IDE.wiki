# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit localement l’éclairage global du client.

## Syntaxe exacte

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## Paramètres

- `value` — Entier facultatif : 0..30, limité à cette plage. Le formulaire sans argument utilise 0 ; Il s'agit d'une écriture, pas d'une lecture.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias transmet Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.
- Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Définit localement l’éclairage global du client.

ExecuteLegacyManualAlias transmet Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias transmet Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetLight`.

Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Définit localement l’éclairage global du client.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Définit localement l’éclairage global du client.

    # Définit localement l’éclairage global du client.
    UO.Light()
End Sub
```

**Explication des paramètres et du déroulement:**

- Définit localement l’éclairage global du client.

### Option explicite

```vb
# Option explicite
#
# Définit localement l’éclairage global du client.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias transmet Arg(0), où l'argument manquant est 0. SetLight
    # attribue à Light.Overall et Light.RealOverall la valeur limitée byte.

    # ExecuteLegacyManualAlias transmet Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.
    UO.Light(15)
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias transmet Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Définit localement l’éclairage global du client.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Serveur suivant
    # Le paquet d'éclairage peut remplacer la valeur.

    # Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**Explication des paramètres et du déroulement:**

- Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
