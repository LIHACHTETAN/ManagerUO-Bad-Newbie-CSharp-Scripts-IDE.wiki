# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.

## Syntaxe exacte

```text
UO.GetUserCodepage() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer - Encoding.Default.CodePage du processus en cours. Il s'agit du codage .NET, et non du codage vocal UO sélectionné.

## Comportement

- Renvoie Encoding.Default.CodePage sans lire les paramètres de profil. La valeur dépend de l'environnement .NET ; il ne peut pas être considéré comme garanti Windows ANSI.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetUserCodepage

Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.

Integer - Encoding.Default.CodePage du processus en cours. Il s'agit du codage .NET, et non du codage vocal UO sélectionné.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetUserCodepage`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.
#
# Integer - Encoding.Default.CodePage du processus en cours. Il s'agit de l'encodage .NET, pas de celui choisi
# codage vocal UO.

Sub Main()
    # Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.

    # Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Explication des paramètres et du déroulement:**

- Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.

### Option explicite

```vb
# Option explicite
#
# Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.
#
# Integer - Encoding.Default.CodePage du processus en cours. Il s'agit de l'encodage .NET, pas de celui choisi
# codage vocal UO.

Sub Main()
    # Renvoie Encoding.Default.CodePage sans lire les paramètres de profil. La valeur dépend de l'environnement
    # .NET; il ne peut pas être considéré comme garanti Windows ANSI.

    # Renvoie Encoding.Default.CodePage sans lire les paramètres de profil. La valeur dépend de l'environnement .NET ; il ne peut pas être considéré comme garanti Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Renvoie Encoding.Default.CodePage sans lire les paramètres de profil. La valeur dépend de l'environnement .NET ; il ne peut pas être considéré comme garanti Windows ANSI.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Renvoie Encoding.Default.CodePage sans lire les paramètres de profil.
#
# Integer - Encoding.Default.CodePage du processus en cours. Il s'agit de l'encodage .NET, pas de celui choisi
# codage vocal UO.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
