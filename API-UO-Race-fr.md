# UO.Race

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la race du personnage à partir du modèle client.

## Syntaxe exacte

```text
UO.Race() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic ni serial.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit la race du personnage à partir du modèle client.

Formulaires enregistrés :
```text
UO.Race() -> Any
```

Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.

Fragment testé C# :
```csharp
case "race": return new InjectionValue(bridge.Race);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie qu'aucun caractère n'est chargé. Ce n'est pas body/graphic ni serial.


## Exemples

### Affichez la valeur actuelle de votre personnage

```vb
# Affichez la valeur actuelle de votre personnage
#
# Lit la race du personnage à partir du modèle client.
#
# Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie non chargé
# personnage. Ce n'est pas body/graphic ni serial.

SUB Main()
    # L'appel sans arguments fait référence à self. La race du personnage est enregistrée dans value.
    # STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

    VAR value = UO.Race()
    UO.Print('Race: ' + STR(value))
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
# Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie non chargé
# personnage. Ce n'est pas body/graphic ni serial.

SUB Main()
    # La valeur est lue une fois sans aucun argument. La race du personnage est utilisée dans le calcul affiché
    # ou état.
    # Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ sauve le serveur
    # unités et limitations décrites ci-dessus.

    VAR value = UO.Race()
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
# Integer - 1=human, 2=elf, 3=gargoyle selon le modèle client. 0 signifie non chargé
# personnage. Ce n'est pas body/graphic ni serial.

SUB Main()
    # Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes
    # entre les images.
    # Changement par rapport : race de personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment.
    # Les événements au cours de cette seconde peuvent être manqués.

    VAR before = UO.Race()
    WAIT(1000)
    VAR after = UO.Race()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes entre les instantanés.
- Changement par rapport : race de personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

---

[ru](API-UO-Race) · [en](API-UO-Race-en) · [uk](API-UO-Race-uk) · [de](API-UO-Race-de) · [fr](API-UO-Race-fr) · [it](API-UO-Race-it) · [es](API-UO-Race-es) · [zh-tw](API-UO-Race-zh-tw) · [ja](API-UO-Race-ja) · [ko](API-UO-Race-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
