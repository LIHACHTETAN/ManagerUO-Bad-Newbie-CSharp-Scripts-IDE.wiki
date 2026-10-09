# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine.

## Syntaxe exacte

```text
UO.GetWeaponAbilities() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Array Capacités Integer ID positives de l'arme actuelle. Le drapeau haut 0x80 est supprimé ; les valeurs nulles sont exclues. Sans Player - un tableau vide.

## Comportement

- Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine. Renvoie le ID disponible, pas le fait du mode actif ni les noms.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetWeaponAbilities

Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine.

Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine. Renvoie le ID disponible, pas le fait du mode actif ni les noms.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine. Renvoie le ID disponible, pas le fait du mode actif ni les noms.

Array Capacités Integer ID positives de l'arme actuelle. Le drapeau haut 0x80 est supprimé ; les valeurs nulles sont exclues. Sans Player - un tableau vide.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWeaponAbilities`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke ID positif dans
# commande originale.
#
# Array Capacités Integer ID positives de l'arme actuelle. Le drapeau haut 0x80 est supprimé ; zéro
# valeurs exclues. Sans Player - un tableau vide.

Sub Main()
    # Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke ID positif dans
    # commande originale.

    # Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine.

### Option explicite

```vb
# Option explicite
#
# Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke ID positif dans
# commande originale.
#
# Array Capacités Integer ID positives de l'arme actuelle. Le drapeau haut 0x80 est supprimé ; zéro
# valeurs exclues. Sans Player - un tableau vide.

Sub Main()
    # Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke ID positif dans
    # commande originale. Renvoie le ID disponible, pas le fait du mode actif ni les noms.

    # Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine. Renvoie le ID disponible, pas le fait du mode actif ni les noms.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke le ID positif dans l'ordre d'origine. Renvoie le ID disponible, pas le fait du mode actif ni les noms.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Bridge lit Player.Abilities, applique ((byte)value & 0x7F), stocke ID positif dans
# commande originale.
#
# Array Capacités Integer ID positives de l'arme actuelle. Le drapeau haut 0x80 est supprimé ; zéro
# valeurs exclues. Sans Player - un tableau vide.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
