# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Génère un court texte du nom et de la santé de l'objet.

## Syntaxe exacte

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Serial/ID d'un objet spécifique : Integer, chaîne décimale/hex ou alias établi self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

## Retour

String au format « nom HP/MaxHP ». Par exemple "Raven 75/100". Pour un objet inconnu, généralement " 0/0" avec un espace en tête. Il s'agit d'un texte, pas d'une structure, d'un Boolean ou d'un aperçu d'état ouvert.

## Comportement

- Lisez GetName/GetHP/GetMaxHP sans demander de mise à jour. N'analysez pas le texte par espace pour obtenir ID ou HP : le nom peut contenir des espaces, utilisez des commandes getter distinctes pour les nombres.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Génère un court texte du nom et de la santé de l'objet. A ce stade, `GetName`, `GetHP`, `GetMaxHP` sont appelés. Lisez GetName/GetHP/GetMaxHP sans demander de mise à jour. N'analysez pas le texte par espace pour obtenir ID ou HP : le nom peut contenir des espaces, utilisez des commandes getter distinctes pour les nombres.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetName

La méthode `GetName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetName`.

#### 3. GetHP

La méthode `GetHP` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetHP`.

#### 4. GetMaxHP

La méthode `GetMaxHP` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMaxHP`.

Résultat de la commande externe : String au format « nom HP/MaxHP ». Par exemple "Raven 75/100". Pour un objet inconnu, généralement " 0/0" avec un espace en tête. Il s'agit d'un texte, pas d'une structure, d'un Boolean ou d'un aperçu d'état ouvert.


## Exemples

### Montrez votre santé

```vb
# Montrez votre santé
#
# Génère un court texte du nom et de la santé de l'objet.
#
# String au format « nom HP/MaxHP ». Par exemple "Raven 75/100". Pour un objet inconnu,
# généralement " 0/0" avec un espace en tête. Il s'agit d'un texte, pas d'une structure, d'un
# Boolean ou d'un aperçu d'état ouvert.

SUB Main()
    # ObjID=self - caractère actuel.
    # Print affiche le texte terminé dans le journal.

    # ObjID=self - caractère actuel.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID=self - caractère actuel.
- Print affiche le texte terminé dans le journal.

### Vérifiez la cible avant de l'afficher

```vb
# Vérifiez la cible avant de l'afficher
#
# Génère un court texte du nom et de la santé de l'objet.
#
# String au format « nom HP/MaxHP ». Par exemple "Raven 75/100". Pour un objet inconnu,
# généralement " 0/0" avec un espace en tête. Il s'agit d'un texte, pas d'une structure, d'un
# Boolean ou d'un aperçu d'état ouvert.

SUB Main()
    # ObjID=serial de la dernière cible.
    # Exists empêche la sortie d'un objet inconnu comme 0/0.

    # ObjID=serial de la dernière cible.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID=serial de la dernière cible.
- Exists empêche la sortie d'un objet inconnu comme 0/0.

### Enregistrez deux photos

```vb
# Enregistrez deux photos
#
# Génère un court texte du nom et de la santé de l'objet.
#
# String au format « nom HP/MaxHP ». Par exemple "Raven 75/100". Pour un objet inconnu,
# généralement " 0/0" avec un espace en tête. Il s'agit d'un texte, pas d'une structure, d'un
# Boolean ou d'un aperçu d'état ouvert.

SUB Main()
    # 500 - millisecondes entre les lectures.
    # Le texte du nom/HP est comparé, pas toutes les caractéristiques du personnage.

    # 500 - millisecondes entre les lectures.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 500 - millisecondes entre les lectures.
- Le texte du nom/HP est comparé, pas toutes les caractéristiques du personnage.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
