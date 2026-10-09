# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Version courte GetGumpsCount : nombre de gumps de serveur actifs.

## Syntaxe exacte

```text
UO.GetGumpCount() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer >= 0 - le nombre de fenêtres, pas l'index de la dernière fenêtre. 0 - la liste est vide.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetGumpCount

Version courte GetGumpsCount : nombre de gumps de serveur actifs. A ce stade, les `GetGumpCount` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGumpCount`.

#### 2. GetGumpCount

La méthode `GetGumpCount` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpCount`.

Résultat de la commande externe : Integer >= 0 - le nombre de fenêtres, pas l'index de la dernière fenêtre. 0 - la liste est vide.


## Exemples

### Vérifiez les fenêtres

```vb
# Vérifiez les fenêtres
#
# Version courte GetGumpsCount : nombre de gumps de serveur actifs.
#
# Integer >= 0 - le nombre de fenêtres, pas l'index de la dernière fenêtre. 0 - la liste est
# vide.

SUB Main()
    # Il n'y a pas d'arguments. count=0 signifie qu'il n'y a aucune fenêtre de serveur dans la liste
    # actuelle.

    # Il n'y a pas d'arguments. count=0 signifie qu'il n'y a aucune fenêtre de serveur dans la liste actuelle.
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments. count=0 signifie qu'il n'y a aucune fenêtre de serveur dans la liste actuelle.

### Liste ID

```vb
# Liste ID
#
# Version courte GetGumpsCount : nombre de gumps de serveur actifs.
#
# Integer >= 0 - le nombre de fenêtres, pas l'index de la dernière fenêtre. 0 - la liste est
# vide.

SUB Main()
    # i est un index avec 0. Le ID résultant identifie les types de fenêtres, pas les positions dans
    # la liste.
    # Si les fenêtres changent au cours de la promenade, la liste doit être relue ; count ne bloque
    # pas l'interface.

    # i est un index avec 0. Le ID résultant identifie les types de fenêtres, pas les positions dans la liste.
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- i est un index avec 0. Le ID résultant identifie les types de fenêtres, pas les positions dans la liste.
- Si les fenêtres changent au cours de la promenade, la liste doit être relue ; count ne bloque pas l'interface.

### Lire le dernier élément de la liste

```vb
# Lire le dernier élément de la liste
#
# Version courte GetGumpsCount : nombre de gumps de serveur actifs.
#
# Integer >= 0 - le nombre de fenêtres, pas l'index de la dernière fenêtre. 0 - la liste est
# vide.

SUB Main()
    # count-1 est le dernier index de la liste actuelle, ce qui ne garantit pas la fenêtre la plus
    # récente. info est vide si la fenêtre a disparu avant la lecture.

    # count-1 est le dernier index de la liste actuelle, ce qui ne garantit pas la fenêtre la plus récente. info est vide si la fenêtre a disparu avant la lecture.
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- count-1 est le dernier index de la liste actuelle, ce qui ne garantit pas la fenêtre la plus récente. info est vide si la fenêtre a disparu avant la lecture.

---

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
