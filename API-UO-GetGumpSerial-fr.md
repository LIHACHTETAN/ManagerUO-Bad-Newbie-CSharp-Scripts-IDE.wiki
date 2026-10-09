# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit serial de l’instance/propriétaire de la fenêtre par index Gump du serveur.

## Syntaxe exacte

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## Paramètres

- `GumpIndex` — Obligatoire Integer est l'index du serveur actif, de 0 à GetGumpsCount()-1. Ce n'est pas GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; Veuillez vérifier GetGumpID/GetGumpSerial avant de continuer.

## Retour

Integer - 32-bit serial de l'instance/propriétaire de la fenêtre. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne s'agit pas du type d'un élément ni d'un index.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Pour une paire appariée serial/GumpID, utilisez un GetGumpInfo : champs info[0] et info[1].

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit serial de l’instance/propriétaire de la fenêtre par index Gump du serveur. A ce stade, les `GetGumpSerial` sont appelés. Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste. Pour une paire serial/GumpID correspondante, utilisez un GetGumpInfo : champs info[0] et info[1].

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

La méthode `GetGumpSerial` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGumpSerial`.

Résultat de la commande externe : Integer - 32-bit serial de l'instance/propriétaire de la fenêtre. 0 est un index invalide (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne s'agit pas du type d'un élément ni d'un index.


## Exemples

### Afficher ID à hex

```vb
# Afficher ID à hex
#
# Lit serial de l’instance/propriétaire de la fenêtre par index Gump du serveur.
#
# Integer - 32-bit serial de l'instance/propriétaire de la fenêtre. 0 est un index invalide
# (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus
# significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne
# s'agit pas du type d'un élément ni d'un index.

SUB Main()
    # 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du
    # Integer négatif.

    # 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du Integer négatif.
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- 0 est le premier index de la liste des serveurs. Hex stocke la représentation binaire du Integer négatif.

### Lire le champ à partir de l'instantané

```vb
# Lire le champ à partir de l'instantané
#
# Lit serial de l’instance/propriétaire de la fenêtre par index Gump du serveur.
#
# Integer - 32-bit serial de l'instance/propriétaire de la fenêtre. 0 est un index invalide
# (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus
# significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne
# s'agit pas du type d'un élément ni d'un index.

SUB Main()
    # Le champ [0] contient serial de l'instance/propriétaire de la fenêtre ; l'instantané contient
    # simultanément des éléments ID et window.

    # Le champ [0] contient serial de l'instance/propriétaire de la fenêtre ; l'instantané contient simultanément des éléments ID et window.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le champ [0] contient serial de l'instance/propriétaire de la fenêtre ; l'instantané contient simultanément des éléments ID et window.

### Limite de la liste de contrôle

```vb
# Limite de la liste de contrôle
#
# Lit serial de l’instance/propriétaire de la fenêtre par index Gump du serveur.
#
# Integer - 32-bit serial de l'instance/propriétaire de la fenêtre. 0 est un index invalide
# (serial=0 peut également être présent dans la fenêtre elle-même). Lorsque le bit le plus
# significatif est défini, Integer est négatif : utilisez Hex(value) pour l'affichage. Il ne
# s'agit pas du type d'un élément ni d'un index.

SUB Main()
    # Avec une liste immuable, count est après le dernier index, donc missing=0. Le dernier index
    # valide est count-1.

    # Avec une liste immuable, count est après le dernier index, donc missing=0. Le dernier index valide est count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**Explication des paramètres et du déroulement:**

- Avec une liste immuable, count est après le dernier index, donc missing=0. Le dernier index valide est count-1.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
