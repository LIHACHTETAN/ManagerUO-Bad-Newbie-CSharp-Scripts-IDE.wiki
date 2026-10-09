# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Change la capacité sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une capacité déjà sélectionnée supprime la sélection.

## Syntaxe exacte

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## Paramètres

- `abilityName` — Nom de capacité ou chaîne numérique résolue par ResolveClassicUOAbilityId ; la valeur inconnue donne 0.
- `abilityId` — Integer de 1 à la longueur catalogue AbilityData.Abilities ; la capacité doit correspondre au primary ou au secondary du personnage actuel.

## Retour

Integer 1 - le client a appelé la capacité actuelle primary/secondary ; 0 - aucun personnage, ID inconnu ou la capacité ne correspond pas à l'arme actuelle.

## Comportement

- 1 décrit l'acceptation d'une demande client, plutôt qu'un accès réussi ou une fuite de ressources par le serveur. ID, qui n'est pas la capacité actuelle de primary/secondary, renvoie 0 même s'il est dans le catalogue.
- GameActions.UsePrimaryAbility/UseSecondaryAbility vérifie le bit 0x80. Lorsque le bit est désactivé, désélectionnez l'autre option et envoyez la capacité sélectionnée ; lorsqu'il est déjà allumé, envoyez ID 0 pour l'éteindre. Ensuite, le bit est commuté. Le retour de 1 confirme l'appel à cette branche client, y compris l'arrêt.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. UseAbility

Active la capacité sélectionnée de l'arme actuelle ; les deux formulaires utilisent le même UseAbility que UO.UseAbility. A ce stade, `ResolveAbility`, `UseAbility` sont appelés. 1 décrit l'acceptation d'une demande client, plutôt qu'un accès réussi ou une fuite de ressources par le serveur. ID, qui n'est pas la capacité actuelle de primary/secondary, renvoie 0 même s'il est dans le catalogue.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UseAbility`.

#### 2. UseAbility

La méthode `UseAbility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `UseAbility` sont appelés.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UseAbility`.

#### 3. ResolveAbility

La méthode `ResolveAbility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResolveAbility`.

#### 4. UseAbility

La méthode `UseAbility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseAbility`.

#### 5. ResolveClassicUOAbilityId

La méthode `ResolveClassicUOAbilityId` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ResolveClassicUOAbilityId`.

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility vérifie le bit 0x80. Lorsque le bit est désactivé, désélectionnez l'autre option et envoyez la capacité sélectionnée ; lorsqu'il est déjà allumé, envoyez ID 0 pour l'éteindre. Ensuite, le bit est commuté. Le retour de 1 confirme l'appel à cette branche client, y compris l'arrêt.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility vérifie le bit 0x80. Lorsque le bit est désactivé, désélectionnez l'autre option et envoyez la capacité sélectionnée ; lorsqu'il est déjà allumé, envoyez ID 0 pour l'éteindre. Ensuite, le bit est commuté. Le retour de 1 confirme l'appel à cette branche client, y compris l'arrêt.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `UseSecondaryAbility`.

Résultat de la commande externe : Integer 1 - le client a appelé la capacité primary/secondary actuelle ; 0 - aucun personnage, ID inconnu ou la capacité ne correspond pas à l'arme actuelle.


## Exemples

### Résoudre le nom de la capacité

```vb
# Résoudre le nom de la capacité
#
# Change la capacité sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une
# capacité déjà sélectionnée supprime la sélection.
#
# Integer 1 - le client a appelé la capacité actuelle primary/secondary ; 0 - aucun personnage,
# ID inconnu ou la capacité ne correspond pas à l'arme actuelle.

SUB Main()
    # La disponibilité dans le catalogue est distincte de la correspondance des armes.

    # La disponibilité dans le catalogue est distincte de la correspondance des armes.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La disponibilité dans le catalogue est distincte de la correspondance des armes.

### Appeler par son nom

```vb
# Appeler par son nom
#
# Change la capacité sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une
# capacité déjà sélectionnée supprime la sélection.
#
# Integer 1 - le client a appelé la capacité actuelle primary/secondary ; 0 - aucun personnage,
# ID inconnu ou la capacité ne correspond pas à l'arme actuelle.

SUB Main()
    # Le nom se résout en ID et est comparé à l'arme actuelle.

    # Le nom se résout en ID et est comparé à l'arme actuelle.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom se résout en ID et est comparé à l'arme actuelle.

### ID invalide

```vb
# ID invalide
#
# Change la capacité sélectionnée de l'arme actuelle via UseAbility : appeler à nouveau une
# capacité déjà sélectionnée supprime la sélection.
#
# Integer 1 - le client a appelé la capacité actuelle primary/secondary ; 0 - aucun personnage,
# ID inconnu ou la capacité ne correspond pas à l'arme actuelle.

SUB Main()
    # Zero est en dehors du répertoire et renvoie 0 sans activation.

    # Zero est en dehors du répertoire et renvoie 0 sans activation.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**Explication des paramètres et du déroulement:**

- Zero est en dehors du répertoire et renvoie 0 sans activation.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
