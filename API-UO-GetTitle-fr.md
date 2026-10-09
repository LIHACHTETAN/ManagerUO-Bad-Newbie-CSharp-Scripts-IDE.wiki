# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

## Syntaxe exacte

```text
UO.GetTitle(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Objet serial/ID obligatoire, non type et non cliloc. Sont autorisés Integer, décimal/chaîne hex, self, backpack, lasttarget, finditem ou le nom AddObject. 0 signifie aucun objet.

## Retour

String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau de propriétés. GetAltName utilise le même champ que GetTitle.

## Comportement

- L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject séparément ; la réponse arrive de manière asynchrone.
- Une chaîne vide est également acceptable pour un caractère existant. La vérification Exists répond à une autre question : si l'objet est chargé.
- Répertoire principal :  Dans cette implémentation, le nom alternatif est mappé au champ Title du personnage.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.

Formulaires enregistrés :
```text
UO.GetTitle(ObjID:Any) -> Any
```

L'appel lui-même lit les données locales, n'attend pas le serveur et n'envoie pas un seul clic. Pour demander un nom/titre, utilisez ClickOnObject séparément ; la réponse arrive de manière asynchrone.

Fragment testé C# :
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetTitle

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Une chaîne vide est également acceptable pour un caractère existant. Le contrôle Exists répond à une autre question : si l'objet est chargé.

Fragment testé C# :
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTitle`.

String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, si l'objet n'est pas un caractère ou si ID est manquant. Ce n'est pas serial, ni un nom complet, ni un tableau de propriétés. GetAltName utilise le même champ que GetTitle.


## Exemples

### Le titre de votre personnage

```vb
# Le titre de votre personnage
#
# Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
#
# String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, l'objet ne l'est pas
# caractère ou ID est manquant. Ce n'est pas serial, ce n'est pas non plus un nom complet, ni un tableau de propriétés. GetAltName
# utilise le même champ que GetTitle.

SUB Main()
    # ObjID=self est le personnage du client actuel.
    # title contient uniquement le titre ; un champ vide ne signifie pas une erreur de script.

    VAR title = UO.GetTitle('self')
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
# Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
#
# String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, l'objet ne l'est pas
# caractère ou ID est manquant. Ce n'est pas serial, ce n'est pas non plus un nom complet, ni un tableau de propriétés. GetAltName
# utilise le même champ que GetTitle.

SUB Main()
    # ObjID=id — serial de la dernière cible. GetName et le titre sont lus séparément.
    # La cible de l'élément n'a pas de champ Title et donnera une chaîne vide.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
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
# Lit le titre du personnage connu du client : par exemple, profession ou signature après le nom.
#
# String — texte du champ Title de Mobile. Chaîne vide si le titre est inconnu, l'objet ne l'est pas
# caractère ou ID est manquant. Ce n'est pas serial, ce n'est pas non plus un nom complet, ni un tableau de propriétés. GetAltName
# utilise le même champ que GetTitle.

SUB Main()
    # 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas le paramètre getter.
    # Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 350 — exemple de pause en millisecondes après un simple clic ; ce n'est pas le paramètre getter.
- Le serveur peut répondre plus tard ou ne pas transférer le titre. Préserver la gestion des chaînes vides.

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
