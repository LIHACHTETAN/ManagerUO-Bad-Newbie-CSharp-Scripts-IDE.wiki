# UO.CharName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom du personnage.

## Syntaxe exacte

```text
UO.CharName() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit selon la langue IDE.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le nom du personnage. A ce stade, les `GetName` sont appelés. Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels. Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

```csharp
case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

Résultat de la commande externe : String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas traduit selon la langue IDE.


## Exemples

### Afficher le texte après la connexion

```vb
# Afficher le texte après la connexion
#
# Lit le nom du personnage.
#
# String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun
# objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas
# traduit selon la langue IDE.

SUB Main()
    # Il n'y a pas de paramètres : lisez self.
    # La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

    # Il n'y a pas de paramètres : lisez self.
    VAR text = UO.CharName()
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
# Lit le nom du personnage.
#
# String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun
# objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas
# traduit selon la langue IDE.

SUB Main()
    # Votre caractère est lu, la valeur est stockée sous forme de ligne.
    # L'opérateur + joint les chaînes ; STR n’est pas nécessaire pour ce résultat.

    # Votre caractère est lu, la valeur est stockée sous forme de ligne.
    VAR text = UO.CharName()
    UO.Print('Player имя: ' + text)
END SUB
```

**Explication des paramètres et du déroulement:**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; STR n’est pas nécessaire pour ce résultat.

### Comparez deux photos

```vb
# Comparez deux photos
#
# Lit le nom du personnage.
#
# String est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun
# objet. Il ne s'agit pas de serial ni du chemin du profil. Le nom/titre du jeu n'est pas
# traduit selon la langue IDE.

SUB Main()
    # Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
    # La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne
    # change ni le nom ni le titre.

    # Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
    VAR previous = UO.CharName()
    WAIT(1000)
    VAR current = UO.CharName()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux appels font référence à self ; WAIT définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

---

[ru](API-UO-CharName) · [en](API-UO-CharName-en) · [uk](API-UO-CharName-uk) · [de](API-UO-CharName-de) · [fr](API-UO-CharName-fr) · [it](API-UO-CharName-it) · [es](API-UO-CharName-es) · [zh-tw](API-UO-CharName-zh-tw) · [ja](API-UO-CharName-ja) · [ko](API-UO-CharName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
