# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la présence de server gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.

## Syntaxe exacte

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Paramètres

- `id` — Forme à un argument : numérique serial, GumpID ou index avec 0. -1 ne sélectionne pas ici le dernier morceau.
- `firstId` — Forme à deux arguments : bit numérique 32 serial, y compris Integer négatif avec le bit le plus significatif.
- `secondId` — Forme à deux arguments : bit 32 exact GumpID. 0 est le nombre exact, pas wildcard. Seul -1 revient à la vérification à argument unique firstId en tant que serial/GumpID/index.

## Retour

Integer — 1, si la fenêtre correspondante existe maintenant ; Sinon, 0. Ne renvoie pas l'index, serial ou le nombre de correspondances.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le contrôle ne sélectionne pas de fenêtre et ne la réserve pas. Le couple ID est vérifié dans son ensemble ; ID avec le bit le plus significatif ne désactive pas le filtre.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GumpExists

Vérifie la présence de server gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.

Formulaires enregistrés :
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

Fragment testé C# :
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GumpExists`.

#### 2. GumpExists

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le contrôle ne sélectionne pas de fenêtre et ne la réserve pas. Le couple ID est vérifié dans son ensemble ; ID avec le bit le plus significatif ne désactive pas le filtre.

Fragment testé C# :
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GumpExists`.

#### 3. GumpExists

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le contrôle ne sélectionne pas de fenêtre et ne la réserve pas. Le couple ID est vérifié dans son ensemble ; ID avec le bit le plus significatif ne désactive pas le filtre.

Fragment testé C# :
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GumpExists`.

Integer — 1, si la fenêtre correspondante existe maintenant ; Sinon, 0. Ne renvoie pas l'index, serial ou le nombre de correspondances.


## Exemples

### Vérifier le ID connu

```vb
# Vérifier le ID connu
#
# Vérifie la présence de server gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.
#
# Integer — 1, si la fenêtre correspondante existe maintenant ; Sinon, 0. Ne renvoie pas l'index
# serial ou nombre de correspondances.

SUB Main()
    # 0x87654321 - le GumpID ou serial souhaité. Un argument ne fait pas de distinction entre ces espaces ID.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x87654321 - le GumpID ou serial souhaité. Un argument ne fait pas de distinction entre ces espaces ID.

### Vérifiez la paire exacte

```vb
# Vérifiez la paire exacte
#
# Vérifie la présence de server gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.
#
# Integer — 1, si la fenêtre correspondante existe maintenant ; Sinon, 0. Ne renvoie pas l'index
# serial ou nombre de correspondances.

SUB Main()
    # Le premier numéro est serial, le second est GumpID. Les deux sont négatifs dans le Integer signé, mais la comparaison
    # enregistre tous les bits 32.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le premier numéro est serial, le second est GumpID. Les deux sont négatifs dans Integer signé, mais la comparaison préserve tous les bits 32.

### Vérifier les identifiants enregistrés

```vb
# Vérifier les identifiants enregistrés
#
# Vérifie la présence de server gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.
#
# Integer — 1, si la fenêtre correspondante existe maintenant ; Sinon, 0. Ne renvoie pas l'index
# serial ou nombre de correspondances.

SUB Main()
    # info[0]/info[1] appartiennent à la même image. exists=1 signifie que la paire est disponible maintenant ; encore une fois
    # une fenêtre ouverte avec la même paire n'est pas différente de la précédente.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- info[0]/info[1] appartiennent à la même image. exists=1 signifie que la paire est disponible maintenant ; une fenêtre rouverte avec la même paire n'est pas différente de la précédente.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
