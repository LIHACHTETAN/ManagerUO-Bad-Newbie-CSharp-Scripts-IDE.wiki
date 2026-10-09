# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ Y de l'objet chargé ou du caractère actuel.

## Syntaxe exacte

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## Paramètres

- `id` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

## Retour

Integer — coordonnée Y. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

## Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.
- Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur X/Y se voit attribuer une position à l'intérieur du Gump ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.
- La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetY

Lit le champ Y de l'objet chargé ou du caractère actuel.

Formulaires enregistrés :
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.

Fragment testé C# :
```csharp
public int GetY() => GetY("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetY`.

#### 2. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

Fragment testé C# :
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetY`.

#### 3. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur X/Y se voit attribuer une position à l'intérieur du Gump ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.

Fragment testé C# :
```csharp
public int GetY(int id) => bridge.GetY(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetY`.

#### 4. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

Fragment testé C# :
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 5. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

Fragment testé C# :
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

Integer — coordonnée Y. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.


## Exemples

### Lisez vos coordonnées

```vb
# Lisez vos coordonnées
#
# Lit le champ Y de l'objet chargé ou du caractère actuel.
#
# Integer — coordonnée Y. Pour un objet inconnu, 0 est renvoyé. Zéro est aussi
# coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

SUB Main()
    # Le formulaire sans argument sélectionne self, le caractère actuel.
    # position contient la coordonnée Y, et non serial.

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le formulaire sans argument sélectionne self, le caractère actuel.
- position contient la coordonnée Y, et non serial.

### Comparer avec le personnage sélectionné

```vb
# Comparer avec le personnage sélectionné
#
# Lit le champ Y de l'objet chargé ou du caractère actuel.
#
# Integer — coordonnée Y. Pour un objet inconnu, 0 est renvoyé. Zéro est aussi
# coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

SUB Main()
    # lasttarget doit pointer vers un personnage ou un objet chargé au sol.
    # delta - différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être
    # négatif.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- lasttarget doit pointer vers un personnage ou un objet chargé au sol.
- delta - différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être négative.

### Rappelez-vous le point et comparez plus tard

```vb
# Rappelez-vous le point et comparez plus tard
#
# Lit le champ Y de l'objet chargé ou du caractère actuel.
#
# Integer — coordonnée Y. Pour un objet inconnu, 0 est renvoyé. Zéro est aussi
# coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

SUB Main()
    # id="self" est une forme explicite de sélection de caractères. WAIT=500 millisecondes.
    # La comparaison montre uniquement la modification de l'axe Y. Changer un autre axe ou tourner ici n'est pas
    # sont pris en compte.

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- id="self" est une forme explicite de sélection de caractères. WAIT=500 millisecondes.
- La comparaison montre uniquement la modification de l'axe Y. Le changement d'un autre axe ou la rotation n'est pas pris en compte ici.

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
