# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ Z de l'objet chargé ou du caractère actuel.

## Syntaxe exacte

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## Paramètres

- `id` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

## Retour

Integer — hauteur de Z. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. La taille peut être négative ; Il ne s’agit pas d’une couche d’équipement ni d’un index statique.

## Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.
- Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur X/Y se voit attribuer une position à l'intérieur du Gump ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.
- La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetZ

Lit le champ Z de l'objet chargé ou du caractère actuel.

Formulaires enregistrés :
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.

Fragment testé C# :
```csharp
public int GetZ() => GetZ("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetZ`.

#### 2. GetZ

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

Fragment testé C# :
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetZ`.

#### 3. GetZ

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur X/Y se voit attribuer une position à l'intérieur du Gump ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.

Fragment testé C# :
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetZ`.

#### 4. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

Fragment testé C# :
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 5. GetZ

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

Fragment testé C# :
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

Integer — hauteur de Z. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. La taille peut être négative ; Il ne s’agit pas d’une couche d’équipement ni d’un index statique.


## Exemples

### Lisez vos coordonnées

```vb
# Lisez vos coordonnées
#
# Lit le champ Z de l'objet chargé ou du caractère actuel.
#
# Integer — hauteur de Z. Pour un objet inconnu, 0 est renvoyé. Zéro est également acceptable
# coordonner. La taille peut être négative ; Il ne s’agit pas d’une couche d’équipement ni d’un index statique.

SUB Main()
    # Le formulaire sans argument sélectionne self, le caractère actuel.
    # position contient la hauteur de Z, et non de serial.

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le formulaire sans argument sélectionne self, le caractère actuel.
- position contient la hauteur de Z, et non de serial.

### Comparer avec le personnage sélectionné

```vb
# Comparer avec le personnage sélectionné
#
# Lit le champ Z de l'objet chargé ou du caractère actuel.
#
# Integer — hauteur de Z. Pour un objet inconnu, 0 est renvoyé. Zéro est également acceptable
# coordonner. La taille peut être négative ; Il ne s’agit pas d’une couche d’équipement ni d’un index statique.

SUB Main()
    # lasttarget doit pointer vers un personnage ou un objet chargé au sol.
    # delta - différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être
    # négatif.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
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
# Lit le champ Z de l'objet chargé ou du caractère actuel.
#
# Integer — hauteur de Z. Pour un objet inconnu, 0 est renvoyé. Zéro est également acceptable
# coordonner. La taille peut être négative ; Il ne s’agit pas d’une couche d’équipement ni d’un index statique.

SUB Main()
    # id="self" est une forme explicite de sélection de caractères. WAIT=500 millisecondes.
    # La comparaison montre uniquement la modification de l'axe Z. Changer un autre axe ou tourner ici n'est pas
    # sont pris en compte.

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- id="self" est une forme explicite de sélection de caractères. WAIT=500 millisecondes.
- La comparaison montre uniquement la modification de l'axe Z. Le changement d'un autre axe ou la rotation n'est pas pris en compte ici.

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
