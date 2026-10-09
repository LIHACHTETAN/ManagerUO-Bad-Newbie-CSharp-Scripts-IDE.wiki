# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime l'objet connu hue.

## Syntaxe exacte

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Paramètres

- `object` — serial/alias en option. Sans argument - bridge.LastTarget, pas self.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur Integer, utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.
- La couleur locale est lisible ; un objet inconnu donne la valeur GetColor selon les règles bridge (généralement 0). Zéro hue en soi ne prouve pas l’absence d’objet.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Imprime l'objet connu hue.

ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur Integer, utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur Integer, utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetColor`.

La couleur locale est lisible ; un objet inconnu donne la valeur GetColor selon les règles bridge (généralement 0). Zéro hue en soi ne prouve pas l’absence d’objet.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Imprime l'objet connu hue.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Imprime l'objet connu hue.

    # Imprime l'objet connu hue.
    UO.InfoColor()
End Sub
```

**Explication des paramètres et du déroulement:**

- Imprime l'objet connu hue.

### Option explicite

```vb
# Option explicite
#
# Imprime l'objet connu hue.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via
    # SystemMessage. Pour la valeur Integer, utilisez GetColor ; cette commande ne renvoie pas le résultat
    # hue.

    # ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur Integer, utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.
    UO.InfoColor("self")
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias lit bridge.GetColor, formate 0x à partir de X4 et sort via SystemMessage. Pour la valeur Integer, utilisez GetColor ; le résultat de cette commande ne renvoie pas hue.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Imprime l'objet connu hue.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La couleur locale est lisible ; un objet inconnu donne la valeur GetColor selon les règles bridge (généralement
    # 0). Zéro hue en soi ne prouve pas l’absence d’objet.

    # La couleur locale est lisible ; un objet inconnu donne la valeur GetColor selon les règles bridge (généralement 0). Zéro hue en soi ne prouve pas l’absence d’objet.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La couleur locale est lisible ; un objet inconnu donne la valeur GetColor selon les règles bridge (généralement 0). Zéro hue en soi ne prouve pas l’absence d’objet.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
