# UO.Sex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le code de sexe et de race à partir du modèle client.

## Syntaxe exacte

```text
UO.Sex() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du Exists(self). Ce n'est pas un simple Boolean female.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le code de sexe et de race à partir du modèle client.

Formulaires enregistrés :
```text
UO.Sex() -> Any
```

Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.

Fragment testé C# :
```csharp
case "sex": return new InjectionValue(bridge.Sex);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité du Exists(self). Ce n'est pas un simple Boolean female.


## Exemples

### Affichez la valeur actuelle de votre personnage

```vb
# Affichez la valeur actuelle de votre personnage
#
# Lit le code de sexe et de race à partir du modèle client.
#
# Integer-code compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité de Exists(self).
# Ce n’est pas un simple Boolean female.

SUB Main()
    # L'appel sans arguments fait référence à self. Le code de sexe et de race est stocké dans value.
    # STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

    VAR value = UO.Sex()
    UO.Print('Sex: ' + STR(value))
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
# male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité de Exists(self).
# Ce n’est pas un simple Boolean female.

SUB Main()
    # La valeur est lue une fois sans aucun argument. Code de sexe et de race utilisé dans le calcul affiché
    # ou état.
    # Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ sauve le serveur
    # unités et limitations décrites ci-dessus.

    VAR value = UO.Sex()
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
# male, 5=gargoyle female. Sans caractère également 0, alors vérifiez la disponibilité de Exists(self).
# Ce n’est pas un simple Boolean female.

SUB Main()
    # Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes
    # entre les images.
    # Le changement est comparé : sexe et code racial. Un exemple ne change rien au monde et n'attend pas
    # infiniment. Les événements au cours de cette seconde peuvent être manqués.

    VAR before = UO.Sex()
    WAIT(1000)
    VAR after = UO.Sex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels sans argument lisent leur valeur actuelle. WAIT(1000) donne une pause en millisecondes entre les instantanés.
- Le changement est comparé : sexe et code racial. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

---

[ru](API-UO-Sex) · [en](API-UO-Sex-en) · [uk](API-UO-Sex-uk) · [de](API-UO-Sex-de) · [fr](API-UO-Sex-fr) · [it](API-UO-Sex-it) · [es](API-UO-Sex-es) · [zh-tw](API-UO-Sex-zh-tw) · [ja](API-UO-Sex-ja) · [ko](API-UO-Sex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
