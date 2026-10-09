# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le code de sexe et de race à partir du modèle client.

## Syntaxe exacte

```text
UO.GetSex() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du Exists(self). Ce n'est pas un simple Boolean female.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. RegisterCharacterGetterAliases

Lit le code de sexe et de race à partir du modèle client. Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels. Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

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

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCharacterGetterAliases`.

#### 2. Invoke

Lit le code de sexe et de race à partir du modèle client. Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du Exists(self). Ce n'est pas un simple Boolean female.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Invoke`.

Résumé des commandes externes : Integer - code compatible : 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du Exists(self). Ce n'est pas un simple Boolean female.


## Exemples

### Affichez la valeur actuelle de votre personnage

```vb
# Affichez la valeur actuelle de votre personnage
#
# Lit le code de sexe et de race à partir du modèle client.
#
# Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du
# Exists(self). Ce n'est pas un simple Boolean female.

SUB Main()
    # L'appel sans arguments fait référence à self. Le code de sexe et de race est stocké dans
    # value.
    # STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

    # L'appel sans arguments fait référence à self. Le code de sexe et de race est stocké dans value.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel sans arguments fait référence à self. Le code de sexe et de race est stocké dans value.
- STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

### Utiliser la valeur dans la validation des applications

```vb
# Utiliser la valeur dans la validation des applications
#
# Lit le code de sexe et de race à partir du modèle client.
#
# Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du
# Exists(self). Ce n'est pas un simple Boolean female.

SUB Main()
    # La valeur est lue une fois sans aucun argument. Le sexe et le code de race sont utilisés dans
    # le calcul ou la condition indiquée.
    # Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites
    # client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

    # La valeur est lue une fois sans aucun argument. Le sexe et le code de race sont utilisés dans le calcul ou la condition indiquée.
    VAR value = UO.GetSex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur est lue une fois sans aucun argument. Le sexe et le code de race sont utilisés dans le calcul ou la condition indiquée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

### Visualisez le changement en une seconde

```vb
# Visualisez le changement en une seconde
#
# Lit le code de sexe et de race à partir du modèle client.
#
# Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du
# Exists(self). Ce n'est pas un simple Boolean female.

SUB Main()
    # Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en
    # millisecondes entre les instantanés.
    # Le changement est comparé : sexe et code racial. Un exemple ne change rien au monde et
    # n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

    # Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes entre les instantanés.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes entre les instantanés.
- Le changement est comparé : sexe et code racial. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
