# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Résout le nom de l'objet en son serial et formate serial en chaîne hex.

## Syntaxe exacte

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## Paramètres

- `id` — Chaîne facultative : alias standard, nom AddObject ou texte numérique (décimal/hex). Sans argument, serial du caractère actuel est utilisé.

## Retour

String de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hex après 0x. Le nom non résolu est donné par "0x00000000". Ce n'est pas type. Le texte numérique est formaté même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

## Comportement

- Les noms d'alias sont lus à partir de l'état actuel du script/client. La chaîne enregistrée serial ne change pas automatiquement si l'alias pointe ensuite vers un autre objet.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetSerial

Résout le nom de l'objet en son serial et formate serial en chaîne hex. Les noms d'alias sont lus à partir de l'état actuel du script/client. La chaîne enregistrée serial ne change pas automatiquement si l'alias pointe ensuite vers un autre objet.

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetSerial`.

#### 2. GetSerial

La méthode `GetSerial` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetSerial`.

Résultat de la commande externe : String de la forme "0x40001234" - un objet serial/ID unique, huit chiffres hex après 0x. Le nom non résolu est donné par "0x00000000". Ce n'est pas type. Le texte numérique est formaté même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.


## Exemples

### Obtenez ID votre personnage

```vb
# Obtenez ID votre personnage
#
# Résout le nom de l'objet en son serial et formate serial en chaîne hex.
#
# String de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hex après 0x. Le
# nom non résolu est donné par "0x00000000". Ce n'est pas type. Le texte numérique est formaté
# même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

SUB Main()
    # Il n'y a aucun paramètre, self est sélectionné.
    # serial - Chaîne hex. La valeur 0x00000000 signifie l'absence de caractère serial.

    # Il n'y a aucun paramètre, self est sélectionné.
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre, self est sélectionné.
- serial - Chaîne hex. La valeur 0x00000000 signifie l'absence de caractère serial.

### Vous pouvez utiliser en toute sécurité le nom de famille que vous avez choisi

```vb
# Vous pouvez utiliser en toute sécurité le nom de famille que vous avez choisi
#
# Résout le nom de l'objet en son serial et formate serial en chaîne hex.
#
# String de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hex après 0x. Le
# nom non résolu est donné par "0x00000000". Ce n'est pas type. Le texte numérique est formaté
# même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

SUB Main()
    # id="lasttarget" se résout en serial de la dernière cible.
    # Exists vérifie la présence de l'objet, GetName lit son nom connu du client.

    # id="lasttarget" se résout en serial de la dernière cible.
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- id="lasttarget" se résout en serial de la dernière cible.
- Exists vérifie la présence de l'objet, GetName lit son nom connu du client.

### Comparer les représentations numériques

```vb
# Comparer les représentations numériques
#
# Résout le nom de l'objet en son serial et formate serial en chaîne hex.
#
# String de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hex après 0x. Le
# nom non résolu est donné par "0x00000000". Ce n'est pas type. Le texte numérique est formaté
# même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

SUB Main()
    # id est une chaîne avec la décimale serial 1073746484.
    # Le résultat 0x40001234 montre le formatage. Ceci est un exemple de nombre, il ne crée pas
    # d'objet et ne garantit pas son existence.

    # id est une chaîne avec la décimale serial 1073746484.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**Explication des paramètres et du déroulement:**

- id est une chaîne avec la décimale serial 1073746484.
- Le résultat 0x40001234 montre le formatage. Ceci est un exemple de nombre, il ne crée pas d'objet et ne garantit pas son existence.

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
