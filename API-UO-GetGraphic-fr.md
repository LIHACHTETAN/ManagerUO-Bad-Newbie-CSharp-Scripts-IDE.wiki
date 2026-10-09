# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.

## Syntaxe exacte

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## Paramètres

- `id` — Serial d'un objet spécifique ou d'un alias résoluble, tel que "self", "backpack", "lasttarget" ou le nom stocké AddObject. Graphic/type n’est pas transmis ici. Le formulaire sans argument utilise self.

## Retour

String de la forme "0x0EED" - objet graphique type/body. Il ne s'agit pas d'un ID/serial unique. Pour un objet inconnu, bridge renvoie graphic 0, formaté en "0x0000". La commande ne renvoie pas true/false.

## Comportement

- La commande lit les données locales du client. Il n'envoie pas target et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetGraphics

Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal. La commande lit les données locales du client. Il n'envoie pas target et ne modifie pas l'objet sur le serveur. Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGraphics`.

#### 2. GetGraphics

La méthode `GetGraphics` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGraphics`.

#### 3. GetGraphics

La méthode `GetGraphics` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetGraphics` sont appelés.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetGraphics`.

#### 4. GetGraphics

La méthode `GetGraphics` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGraphics`.

Résultat de la commande externe : String de la forme "0x0EED" - graphique type/body de l'objet. Il ne s'agit pas d'un ID/serial unique. Pour un objet inconnu, bridge renvoie graphic 0, formaté en "0x0000". La commande ne renvoie pas true/false.


## Exemples

### Vérifiez type de l'élément trouvé

```vb
# Vérifiez type de l'élément trouvé
#
# Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.
#
# String de la forme "0x0EED" - objet graphique type/body. Il ne s'agit pas d'un ID/serial
# unique. Pour un objet inconnu, bridge renvoie graphic 0, formaté en "0x0000". La commande ne
# renvoie pas true/false.

SUB Main()
    # FindType reçoit l'or type et rend serial.
    # GetGraphic(serial) renvoie le texte "0x0EED" ; les variables item et graphic ont des
    # significations différentes.

    # FindType reçoit l'or type et rend serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType reçoit l'or type et rend serial.
- GetGraphic(serial) renvoie le texte "0x0EED" ; les variables item et graphic ont des significations différentes.

### Lisez body votre personnage

```vb
# Lisez body votre personnage
#
# Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.
#
# String de la forme "0x0EED" - objet graphique type/body. Il ne s'agit pas d'un ID/serial
# unique. Pour un objet inconnu, bridge renvoie graphic 0, formaté en "0x0000". La commande ne
# renvoie pas true/false.

SUB Main()
    # Le formulaire sans argument utilise self.
    # body est le code d'apparence du personnage, pas son serial.

    # Le formulaire sans argument utilise self.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le formulaire sans argument utilise self.
- body est le code d'apparence du personnage, pas son serial.

### Passer la lecture graphic à une nouvelle recherche

```vb
# Passer la lecture graphic à une nouvelle recherche
#
# Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.
#
# String de la forme "0x0EED" - objet graphique type/body. Il ne s'agit pas d'un ID/serial
# unique. Pour un objet inconnu, bridge renvoie graphic 0, formaté en "0x0000". La commande ne
# renvoie pas true/false.

SUB Main()
    # lastobject - échantillon ; graphic est la chaîne hex, que FindType accepte comme type.
    # -1 autorise n'importe quelle couleur, backpack spécifie la zone de recherche. sameType est à
    # nouveau serial.

    # lastobject - échantillon ; graphic est la chaîne hex, que FindType accepte comme type.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- lastobject - échantillon ; graphic est la chaîne hex, que FindType accepte comme type.
- -1 autorise n'importe quelle couleur, backpack spécifie la zone de recherche. sameType est à nouveau serial.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
