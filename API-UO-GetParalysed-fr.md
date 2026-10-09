# UO.GetParalysed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l’indicateur de paralysie d’un mobile connu du client.

## Syntaxe exacte

```text
UO.GetParalysed() -> Integer
UO.GetParalysed(value:Any) -> Integer
```

## Paramètres

- `value` — Serial/ID facultatif du mobile : entier, chaîne hexadécimale, self, lasttarget, autre alias standard ou nom AddObject. Ce n’est pas un graphic/type. Sans argument, self est choisi. Un alias inconnu donne 0 ; aucun curseur de ciblage ne s’ouvre.

## Retour

Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée restante et 0 ne garantit pas la possibilité de se déplacer.

## Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les variantes Is/Get, GetParalisa, Frozen et GetLocked lisent le même drapeau.
- La lecture est locale. Elle n’applique ni ne guérit la paralysie, n’attend pas sa fin et ne demande pas d’actualisation au serveur.
- Pour ce prédicat, value = TRUE, value = 1 et IF value sont équivalents. TRUE/FALSE s’écrivent sans guillemets. Le résultat est un indicateur, pas une quantité ou un ID.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. RegisterCharacterGetterAliases

Lit l’indicateur de paralysie d’un mobile connu du client. Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les variantes Is/Get, GetParalisa, Frozen et GetLocked lisent le même drapeau. La lecture est locale. Elle n’applique ni ne guérit la paralysie, n’attend pas sa fin et ne demande pas d’actualisation au serveur. Pour ce prédicat, value = TRUE, value = 1 et IF value sont équivalents. TRUE/FALSE s’écrivent sans guillemets. Le résultat est un indicateur, pas une quantité ou un ID.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddState(Func<int, int> getter, params string[] names)
            {
                AddInteger(() => getter(bridge.Self), names);
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 1))
                        metadata.Add(new NativeSubrutineDefinition(name,
                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));
                }
            }

AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCharacterGetterAliases`.

#### 2. GetLocked

La méthode `GetLocked` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLocked`.

Résultat de la commande externe : Integer Boolean : 1 = TRUE - mobile chargé a le drapeau IsParalyzed ; 0 = FALSE - aucun indicateur, mobile est inconnu, supprimé ou l'objet est un élément. Ce n’est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec le résultat de 0.


## Exemples

### Tester self avec TRUE

```vb
# Tester self avec TRUE
#
# Lit l’indicateur de paralysie d’un mobile connu du client.
#
# Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est
# absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée
# restante et 0 ne garantit pas la possibilité de se déplacer.

SUB Main()
    # Les parenthèses vides choisissent self. state conserve un instantané ; TRUE est la constante
    # numérique 1.
    # FALSE n’exclut pas un mur, une endurance épuisée ou une autre cause d’immobilité.

    VAR state = UO.GetParalysed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les parenthèses vides choisissent self. state conserve un instantané ; TRUE est la constante numérique 1.
- FALSE n’exclut pas un mur, une endurance épuisée ou une autre cause d’immobilité.

### Tester le mobile sélectionné

```vb
# Tester le mobile sélectionné
#
# Lit l’indicateur de paralysie d’un mobile connu du client.
#
# Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est
# absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée
# restante et 0 ne garantit pas la possibilité de se déplacer.

SUB Main()
    # target conserve le serial de la dernière cible en hexadécimal. IsNpc vérifie un mobile chargé,
    # joueurs compris.
    # L’argument désigne ce target enregistré. Il n’ouvre pas de curseur et ne change pas
    # lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetParalysed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- target conserve le serial de la dernière cible en hexadécimal. IsNpc vérifie un mobile chargé, joueurs compris.
- L’argument désigne ce target enregistré. Il n’ouvre pas de curseur et ne change pas lasttarget.

### Attendre la fin avec une limite

```vb
# Attendre la fin avec une limite
#
# Lit l’indicateur de paralysie d’un mobile connu du client.
#
# Integer Boolean : 1 = TRUE si un mobile chargé porte IsParalyzed ; 0 = FALSE si ce drapeau est
# absent, si le mobile est inconnu ou supprimé, ou si l’objet est un item. Ce n’est pas la durée
# restante et 0 ne garantit pas la possibilité de se déplacer.

SUB Main()
    # Au plus dix attentes de 100 ms. Chaque appel sans argument relit self.
    # Après la boucle, la présence de self est vérifiée séparément. L’observation dure environ une
    # seconde plus l’exécution ; elle ne garantit pas la guérison.

    VAR attempts = 0
    WHILE UO.GetParalysed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.GetParalysed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Au plus dix attentes de 100 ms. Chaque appel sans argument relit self.
- Après la boucle, la présence de self est vérifiée séparément. L’observation dure environ une seconde plus l’exécution ; elle ne garantit pas la guérison.

---

[ru](API-UO-GetParalysed) · [en](API-UO-GetParalysed-en) · [uk](API-UO-GetParalysed-uk) · [de](API-UO-GetParalysed-de) · [fr](API-UO-GetParalysed-fr) · [it](API-UO-GetParalysed-it) · [es](API-UO-GetParalysed-es) · [zh-tw](API-UO-GetParalysed-zh-tw) · [ja](API-UO-GetParalysed-ja) · [ko](API-UO-GetParalysed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
