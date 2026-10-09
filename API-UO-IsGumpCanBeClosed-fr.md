# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.

## Syntaxe exacte

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Integer — 1, si la fenêtre existe et que CanCloseWithRightClick est activé ; sinon 0. Ceci n'est pas dû à la fermeture ou à la présence du bouton Cancel.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- NoClose interdit CloseSimpleGump ; la possibilité d'envoyer ButtonID au serveur est une action distincte.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.

Formulaires enregistrés :
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

NoClose interdit CloseSimpleGump ; la possibilité d'envoyer ButtonID au serveur est une action distincte.

Fragment testé C# :
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsGumpCanBeClosed`.

Integer — 1, si la fenêtre existe et que CanCloseWithRightClick est activé ; sinon 0. Ceci n'est pas dû à la fermeture ou à la présence du bouton Cancel.


## Exemples

### Fermeture conditionnelle

```vb
# Fermeture conditionnelle
#
# Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.
#
# Integer — 1, si la fenêtre existe et que CanCloseWithRightClick est activé ; sinon 0. Ce n'est pas le résultat
# fermeture et absence de présence du bouton Cancel.

SUB Main()
    # 0 — index de fenêtre. La vérification et la clôture sont des défis différents ; l'indice peut changer entre eux.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 — index de fenêtre. La vérification et la clôture sont des défis différents ; l'indice peut changer entre eux.

### Afficher l'interdiction de fermeture

```vb
# Afficher l'interdiction de fermeture
#
# Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.
#
# Integer — 1, si la fenêtre existe et que CanCloseWithRightClick est activé ; sinon 0. Ce n'est pas le résultat
# fermeture et absence de présence du bouton Cancel.

SUB Main()
    # closable=0 pour une fenêtre existante signifie que la fermeture est interdite et non l'absence de fenêtre.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- closable=0 pour une fenêtre existante signifie que la fermeture est interdite et non l'absence de fenêtre.

### Index invalide

```vb
# Index invalide
#
# Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.
#
# Integer — 1, si la fenêtre existe et que CanCloseWithRightClick est activé ; sinon 0. Ce n'est pas le résultat
# fermeture et absence de présence du bouton Cancel.

SUB Main()
    # -1 n'est pas valide pour cette commande d'index et renvoie 0 ; ce n'est pas la dernière sélection de fenêtre.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- -1 n'est pas valide pour cette commande d'index et renvoie 0 ; ce n'est pas la dernière sélection de fenêtre.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
