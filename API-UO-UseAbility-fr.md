# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la capacité disponible pour l’arme actuelle.

## Syntaxe exacte

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Paramètres

- `abilityName` — Le nom de la capacité est soit Integer ID 1..AbilityData.Abilities.Length. Les noms sont normalisés : seuls les lettres/chiffres sont stockés et comparés en majuscules. Le texte numérique signifie ID.
- `abilityId` — Le nom de la capacité est soit Integer ID 1..AbilityData.Abilities.Length. Les noms sont normalisés : seuls les lettres/chiffres sont stockés et comparés en majuscules. Le texte numérique signifie ID.

## Retour

Integer Boolean : 1 - ID correspond à la capacité principale/secondaire du Player actuel et le GameActions correspondant est invoqué ; 0 - pas de Player, ID/nom inconnu ou la capacité n'appartient pas à l'arme actuelle.

## Comportement

- La forme chaîne utilise ResolveAbility ; numérique immédiatement bridge.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis invoque UsePrimaryAbility ou UseSecondaryAbility.
- Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un hit, d'une dépense mana ou d'une activation par le serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.
- GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. UseAbility

Demande la capacité disponible pour l’arme actuelle.

La forme chaîne utilise ResolveAbility ; numérique immédiatement bridge.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis invoque UsePrimaryAbility ou UseSecondaryAbility.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UseAbility`.

#### 2. ResolveClassicUOAbilityId

La forme chaîne utilise ResolveAbility ; numérique immédiatement bridge.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis invoque UsePrimaryAbility ou UseSecondaryAbility.

Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un hit, d'une dépense mana ou d'une activation par le serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResolveClassicUOAbilityId`.

#### 3. UseAbility

Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un hit, d'une dépense mana ou d'une activation par le serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.

Integer Boolean : 1 - ID correspond à la capacité principale/secondaire du Player actuel et le GameActions correspondant est invoqué ; 0 - pas de Player, ID/nom inconnu ou la capacité n'appartient pas à l'arme actuelle.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseAbility`.

#### 4. UsePrimaryAbility

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

Origine du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

Origine du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `UseSecondaryAbility`.

Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un hit, d'une dépense mana ou d'une activation par le serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande la capacité disponible pour l’arme actuelle.
#
# Integer Boolean : 1 - ID correspondait à la capacité principale/secondaire du Player actuel et
# le GameActions correspondant est appelé ; 0 - pas de Player, ID/nom ou capacité inconnu non
# appartient à l'arme actuelle.

Sub Main()
    # Demande la capacité disponible pour l’arme actuelle.

    # Demande la capacité disponible pour l’arme actuelle.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande la capacité disponible pour l’arme actuelle.

### Option explicite

```vb
# Option explicite
#
# Demande la capacité disponible pour l’arme actuelle.
#
# Integer Boolean : 1 - ID correspondait à la capacité principale/secondaire du Player actuel et
# le GameActions correspondant est appelé ; 0 - pas de Player, ID/nom ou capacité inconnu non
# appartient à l'arme actuelle.

Sub Main()
    # La forme chaîne utilise ResolveAbility ; numérique immédiatement bridge.UseAbility. Masques Bridge
    # 0x80 sur deux capacités actuelles et correspond à ID, puis appelle UsePrimaryAbility ou
    # UseSecondaryAbility.

    # La forme chaîne utilise ResolveAbility ; numérique immédiatement bridge.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis invoque UsePrimaryAbility ou UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La forme chaîne utilise ResolveAbility ; numérique immédiatement bridge.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis invoque UsePrimaryAbility ou UseSecondaryAbility.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande la capacité disponible pour l’arme actuelle.
#
# Integer Boolean : 1 - ID correspondait à la capacité principale/secondaire du Player actuel et
# le GameActions correspondant est appelé ; 0 - pas de Player, ID/nom ou capacité inconnu non
# appartient à l'arme actuelle.

Sub Main()
    # Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un succès, d'une dépense mana ou d'une activation.
    # serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.

    # Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un hit, d'une dépense mana ou d'une activation par le serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un hit, d'une dépense mana ou d'une activation par le serveur. ID disponible lire GetWeaponAbilities, le nom actif est GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
