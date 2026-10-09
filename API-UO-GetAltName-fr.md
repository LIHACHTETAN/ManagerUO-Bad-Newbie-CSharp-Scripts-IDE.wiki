# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

## Syntaxe exacte

```text
UO.GetAltName(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Objet serial/ID obligatoire, non type et non cliloc. Sont autorisés Integer, décimal/chaîne hex, self, backpack, lasttarget, finditem ou le nom AddObject. 0 signifie aucun objet.

## Retour

String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau de propriétés. GetAltName utilise le même champ que GetTitle.

## Comportement

- L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject séparément ; la réponse arrive de manière asynchrone.
- Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé.
- Répertoire principal :  Dans cette implémentation, le nom alternatif est mappé au champ Title du personnage.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom. A ce stade, les `GetAltName` sont appelés. L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject séparément ; la réponse arrive de manière asynchrone. Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé. Répertoire principal :  Dans cette implémentation, le nom alternatif est mappé au champ Title du personnage.

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetAltName

La méthode `GetAltName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetAltName(int id) => GetTitle(id);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetAltName`.

Résultat de la commande externe : String - texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau de propriétés. GetAltName utilise le même champ que GetTitle.


## Exemples

### Le titre de votre personnage

```vb
# Le titre de votre personnage
#
# Lit le titre du personnage connu du client : par exemple, profession ou signature après le
# nom.
#
# String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est
# pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau
# de propriétés. GetAltName utilise le même champ que GetTitle.

SUB Main()
    # ObjID=self est le personnage du client actuel.
    # title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

    # ObjID=self est le personnage du client actuel.
    VAR title = UO.GetAltName('self')
    UO.Print(title)
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID=self est le personnage du client actuel.
- title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

### Vérifiez le caractère sélectionné

```vb
# Vérifiez le caractère sélectionné
#
# Lit le titre du personnage connu du client : par exemple, profession ou signature après le
# nom.
#
# String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est
# pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau
# de propriétés. GetAltName utilise le même champ que GetTitle.

SUB Main()
    # ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
    # La cible de l'élément n'a pas de champ Title et donnera une chaîne vide.

    # ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
- La cible de l'élément n'a pas de champ Title et donnera une chaîne vide.

### Demander le nom avant de lire

```vb
# Demander le nom avant de lire
#
# Lit le titre du personnage connu du client : par exemple, profession ou signature après le
# nom.
#
# String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est
# pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau
# de propriétés. GetAltName utilise le même champ que GetTitle.

SUB Main()
    # 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas le paramètre
    # getter.
    # Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des
    # chaînes vides.

    # 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas le paramètre getter.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas le paramètre getter.
- Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
