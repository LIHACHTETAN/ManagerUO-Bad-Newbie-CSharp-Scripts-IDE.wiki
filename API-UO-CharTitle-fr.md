# UO.CharTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le titre du personnage.

## Syntaxe exacte

```text
UO.CharTitle() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit selon la langue IDE.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le titre du personnage. Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels. Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

```csharp
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de l'équipe externe : String est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit selon la langue IDE.


## Exemples

### Afficher le texte après la connexion

```vb
# Afficher le texte après la connexion
#
# Lit le titre du personnage.
#
# String est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou
# aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas
# traduit selon la langue IDE.

SUB Main()
    # Il n'y a pas de paramètres : lisez self.
    # La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

    # Il n'y a pas de paramètres : lisez self.
    VAR text = UO.CharTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas de paramètres : lisez self.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

### Ajouter du texte au message du journal

```vb
# Ajouter du texte au message du journal
#
# Lit le titre du personnage.
#
# String est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou
# aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas
# traduit selon la langue IDE.

SUB Main()
    # Votre caractère est lu, la valeur est stockée sous forme de ligne.
    # L'opérateur + joint les chaînes ; STR n’est pas nécessaire pour ce résultat.

    # Votre caractère est lu, la valeur est stockée sous forme de ligne.
    VAR text = UO.CharTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Explication des paramètres et du déroulement:**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; STR n’est pas nécessaire pour ce résultat.

### Comparez deux photos

```vb
# Comparez deux photos
#
# Lit le titre du personnage.
#
# String est un titre connu du client. Une chaîne vide signifie une valeur vide/inconnue ou
# aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas
# traduit selon la langue IDE.

SUB Main()
    # Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
    # La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne
    # change ni le nom ni le titre.

    # Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
    VAR previous = UO.CharTitle()
    WAIT(1000)
    VAR current = UO.CharTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

---

[ru](API-UO-CharTitle) · [en](API-UO-CharTitle-en) · [uk](API-UO-CharTitle-uk) · [de](API-UO-CharTitle-de) · [fr](API-UO-CharTitle-fr) · [it](API-UO-CharTitle-it) · [es](API-UO-CharTitle-es) · [zh-tw](API-UO-CharTitle-zh-tw) · [ja](API-UO-CharTitle-ja) · [ko](API-UO-CharTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
