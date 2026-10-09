# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom du fragment.

## Syntaxe exacte

```text
UO.ProfileShardName() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String — texte du champ bridge.ShardName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion ni un ID numérique.

## Comportement

- ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le nom du fragment.

String — texte du champ bridge.ShardName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion ni un ID numérique.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit le nom du fragment.
#
# String — texte du champ bridge.ShardName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas
# signe de connexion et non numérique ID.

Sub Main()
    # Lit le nom du fragment.

    # Lit le nom du fragment.
    Dim value = UO.ProfileShardName()
    UO.Print(value)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit le nom du fragment.

### Option explicite

```vb
# Option explicite
#
# Lit le nom du fragment.
#
# String — texte du champ bridge.ShardName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas
# signe de connexion et non numérique ID.

Sub Main()
    # ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier la sélection de profil ou
    # serveur.

    # ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.
    Dim value = UO.ProfileShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility renvoie bridge.ShardName sans modifier le profil ou la sélection du serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit le nom du fragment.
#
# String — texte du champ bridge.ShardName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas
# signe de connexion et non numérique ID.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
