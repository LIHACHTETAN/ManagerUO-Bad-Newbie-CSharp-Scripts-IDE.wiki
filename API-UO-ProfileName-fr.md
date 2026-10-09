# UO.ProfileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom du profil actuel.

## Syntaxe exacte

```text
UO.ProfileName() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String — texte du champ bridge.ProfileName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion ni un ID numérique.

## Comportement

- ExecuteClientApiCompatibility renvoie bridge.ProfileName sans modifier le profil ou la sélection du serveur.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le nom du profil actuel.

String — texte du champ bridge.ProfileName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas un signe de connexion ni un ID numérique.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit le nom du profil actuel.
#
# String — texte du champ bridge.ProfileName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas
# signe de connexion et non numérique ID.

Sub Main()
    # Lit le nom du profil actuel.

    # Lit le nom du profil actuel.
    Dim value = UO.ProfileName()
    UO.Print(value)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit le nom du profil actuel.

### Option explicite

```vb
# Option explicite
#
# Lit le nom du profil actuel.
#
# String — texte du champ bridge.ProfileName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas
# signe de connexion et non numérique ID.

Sub Main()
    # ExecuteClientApiCompatibility renvoie bridge.ProfileName sans modifier la sélection de profil ou
    # serveur.

    # ExecuteClientApiCompatibility renvoie bridge.ProfileName sans modifier le profil ou la sélection du serveur.
    Dim value = UO.ProfileName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility renvoie bridge.ProfileName sans modifier le profil ou la sélection du serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit le nom du profil actuel.
#
# String — texte du champ bridge.ProfileName ; sans données disponibles, une chaîne vide est possible. Ce n'est pas
# signe de connexion et non numérique ID.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.ProfileName()
    UO.Wait(500)
    Dim after = UO.ProfileName()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-ProfileName) · [en](API-UO-ProfileName-en) · [uk](API-UO-ProfileName-uk) · [de](API-UO-ProfileName-de) · [fr](API-UO-ProfileName-fr) · [it](API-UO-ProfileName-it) · [es](API-UO-ProfileName-es) · [zh-tw](API-UO-ProfileName-zh-tw) · [ja](API-UO-ProfileName-ja) · [ko](API-UO-ProfileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
