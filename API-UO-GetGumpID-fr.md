# UO.GetGumpID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l'identifiant du type de fenêtre GumpID à partir de l'index Gump du serveur.

## Syntaxe exacte

```text
UO.GetGumpID(GumpIndex:Any) -> Integer
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Integer — Identificateur de bits 32 du type de fenêtre GumpID. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne s'agit pas du type d'un élément ni d'un index.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Pour une paire appariée serial/GumpID, utilisez un GetGumpInfo : champs info[0] et info[1].

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit l'identifiant du type de fenêtre GumpID à partir de l'index Gump du serveur. A ce stade, les `GetGumpId` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. Pour une paire serial/GumpID correspondante, utilisez un GetGumpInfo : champs info[0] et info[1].

```csharp
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetGumpId

La méthode `GetGumpId` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpId`.

Résultat de la commande externe : Integer - Identifiant 32-bit du type de fenêtre GumpID. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne s'agit pas du type d'un élément ni d'un index.


## Exemples

### Afficher ID à hex

```vb
# Afficher ID à hex
#
# Lit l'identifiant du type de fenêtre GumpID à partir de l'index Gump du serveur.
#
# Integer — Identificateur de bits 32 du type de fenêtre GumpID. 0 est un index invalide
# (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus
# significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne
# s'agit pas du type d'un élément ni d'un index.

SUB Main()
    # 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du
    # Integer négatif.

    # 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du Integer négatif.
    VAR value = UO.GetGumpID(0)
    UO.Print(Hex(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du Integer négatif.

### Lire le champ à partir de l'instantané

```vb
# Lire le champ à partir de l'instantané
#
# Lit l'identifiant du type de fenêtre GumpID à partir de l'index Gump du serveur.
#
# Integer — Identificateur de bits 32 du type de fenêtre GumpID. 0 est un index invalide
# (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus
# significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne
# s'agit pas du type d'un élément ni d'un index.

SUB Main()
    # Le champ [1] contient l'identifiant du type de fenêtre GumpID ; l'instantané contient
    # simultanément des éléments ID et window.

    # Le champ [1] contient l'identifiant du type de fenêtre GumpID ; l'instantané contient simultanément des éléments ID et window.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[1]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le champ [1] contient l'identifiant du type de fenêtre GumpID ; l'instantané contient simultanément des éléments ID et window.

### Limite de la liste de contrôle

```vb
# Limite de la liste de contrôle
#
# Lit l'identifiant du type de fenêtre GumpID à partir de l'index Gump du serveur.
#
# Integer — Identificateur de bits 32 du type de fenêtre GumpID. 0 est un index invalide
# (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus
# significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne
# s'agit pas du type d'un élément ni d'un index.

SUB Main()
    # Avec une liste immuable, count est après le dernier index, donc missing=0. Le dernier index
    # valide est count-1.

    # Avec une liste immuable, count est après le dernier index, donc missing=0. Le dernier index valide est count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpID(count)
    UO.Print(Hex(missing))
END SUB
```

**Explication des paramètres et du déroulement:**

- Avec une liste immuable, count est après le dernier index, donc missing=0. Le dernier index valide est count-1.

---

[ru](API-UO-GetGumpID) · [en](API-UO-GetGumpID-en) · [uk](API-UO-GetGumpID-uk) · [de](API-UO-GetGumpID-de) · [fr](API-UO-GetGumpID-fr) · [it](API-UO-GetGumpID-it) · [es](API-UO-GetGumpID-es) · [zh-tw](API-UO-GetGumpID-zh-tw) · [ja](API-UO-GetGumpID-ja) · [ko](API-UO-GetGumpID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
