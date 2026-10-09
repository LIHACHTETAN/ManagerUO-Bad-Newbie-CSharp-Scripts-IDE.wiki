# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la race du personnage à partir du modèle client.

## Syntaxe exacte

```text
UO.GetRace() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic ni serial.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. RegisterCharacterGetterAliases

Lit la race du personnage à partir du modèle client. Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels. Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCharacterGetterAliases`.

#### 2. Invoke

Lit la race du personnage à partir du modèle client. Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic ni serial.

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Invoke`.

Résultat de la commande externe : Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic ni serial.


## Exemples

### Affichez la valeur actuelle de votre personnage

```vb
# Affichez la valeur actuelle de votre personnage
#
# Lit la race du personnage à partir du modèle client.
#
# Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère
# n'est chargé. Ce n'est pas body/graphic ni serial.

SUB Main()
    # L'appel sans arguments fait référence à self. La race du personnage est enregistrée dans
    # value.
    # STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

    # L'appel sans arguments fait référence à self. La race du personnage est enregistrée dans value.
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel sans arguments fait référence à self. La race du personnage est enregistrée dans value.
- STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

### Utiliser la valeur dans la validation des applications

```vb
# Utiliser la valeur dans la validation des applications
#
# Lit la race du personnage à partir du modèle client.
#
# Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère
# n'est chargé. Ce n'est pas body/graphic ni serial.

SUB Main()
    # La valeur est lue une fois sans aucun argument. La race du personnage est utilisée dans le
    # calcul ou la condition affichée.
    # Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites
    # client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

    # La valeur est lue une fois sans aucun argument. La race du personnage est utilisée dans le calcul ou la condition affichée.
    VAR value = UO.GetRace()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur est lue une fois sans aucun argument. La race du personnage est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

### Visualisez le changement en une seconde

```vb
# Visualisez le changement en une seconde
#
# Lit la race du personnage à partir du modèle client.
#
# Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère
# n'est chargé. Ce n'est pas body/graphic ni serial.

SUB Main()
    # Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en
    # millisecondes entre les instantanés.
    # Changement par rapport : race de personnage. Un exemple ne change rien au monde et n’attend
    # pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

    # Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes entre les instantanés.
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes entre les instantanés.
- Changement par rapport : race de personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
