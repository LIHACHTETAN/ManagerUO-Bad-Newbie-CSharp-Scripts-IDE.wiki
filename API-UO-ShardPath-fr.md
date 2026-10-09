# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le chemin du profil actuel.

## Syntaxe exacte

```text
UO.ShardPath() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String — texte du champ bridge.CurrentProfilePath ; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion ni un ID numérique.

## Comportement

- ExecuteClientApiCompatibility renvoie bridge.CurrentProfilePath sans modifier le profil ou la sélection du serveur.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le chemin du profil actuel.

String — texte du champ bridge.CurrentProfilePath ; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion ni un ID numérique.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit le chemin du profil actuel.
#
# String — texte du champ bridge.CurrentProfilePath ; sans données disponibles, une chaîne vide est possible.
# Ce n'est pas un signe de connexion ni un ID numérique.

Sub Main()
    # Lit le chemin du profil actuel.

    # Lit le chemin du profil actuel.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit le chemin du profil actuel.

### Option explicite

```vb
# Option explicite
#
# Lit le chemin du profil actuel.
#
# String — texte du champ bridge.CurrentProfilePath ; sans données disponibles, une chaîne vide est possible.
# Ce n'est pas un signe de connexion ni un ID numérique.

Sub Main()
    # ExecuteClientApiCompatibility renvoie bridge.CurrentProfilePath sans modifier la sélection
    # profil ou serveur.

    # ExecuteClientApiCompatibility renvoie bridge.CurrentProfilePath sans modifier le profil ou la sélection du serveur.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility renvoie bridge.CurrentProfilePath sans modifier le profil ou la sélection du serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit le chemin du profil actuel.
#
# String — texte du champ bridge.CurrentProfilePath ; sans données disponibles, une chaîne vide est possible.
# Ce n'est pas un signe de connexion ni un ID numérique.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
