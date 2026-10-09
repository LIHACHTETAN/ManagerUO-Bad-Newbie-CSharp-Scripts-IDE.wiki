# UO.GetX

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le champ X de l'objet chargé ou du caractère actuel.

## Syntaxe exacte

```text
UO.GetX() -> Integer
UO.GetX(ObjID:Any) -> Any
UO.GetX(id:Integer) -> Integer
UO.GetX(id:String) -> Integer
```

## Paramètres

- `id` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.
- `ObjID` — Objet Serial/ID, pas graphic/type. Numéro, chaîne hex, nom standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse ou nom AddObject. L'alias doit être défini ; l'existence est vérifiée par Exists. Le formulaire enregistré sans arguments utilise self.

## Retour

Integer — coordonnée X. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

## Comportement

- Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.
- Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.
- Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur X/Y se voit attribuer une position à l'intérieur du Gump ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.
- La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetX

Lit le champ X de l'objet chargé ou du caractère actuel.

Formulaires enregistrés :
```text
UO.GetX() -> Integer
UO.GetX(id:String) -> Integer
UO.GetX(id:Integer) -> Integer
UO.GetX(ObjID:Any) -> Any
```

Les dernières données déjà connues du client sont lues ; la demande de mise à jour n'est pas envoyée au serveur.

Fragment testé C# :
```csharp
public int GetX() => GetX("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetX`.

#### 2. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Un objet inconnu et une propriété qui n'a pas encore été récupérée peuvent avoir une valeur nulle/vide. Vérifiez Exists et les conditions d'une action spécifique.

Fragment testé C# :
```csharp
public int GetX(string id) => GetX(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetX`.

#### 3. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour un personnage ou un objet au sol, il s'agit de la coordonnée mondiale. L'article à l'intérieur du conteneur X/Y se voit attribuer une position à l'intérieur du Gump ; la commande ne les traduit pas dans les coordonnées mondiales du propriétaire.

Fragment testé C# :
```csharp
public int GetX(int id) => bridge.GetX(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetX`.

#### 4. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

Fragment testé C# :
```csharp
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 5. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La coordonnée actuelle de l'objet est lue. Les étapes en attente de confirmation ne sont pas converties en calculs d'itinéraire par cette commande.

Fragment testé C# :
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

Integer — coordonnée X. Pour un objet inconnu, 0 est renvoyé. Zéro est également une coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.


## Exemples

### Lisez vos coordonnées

```vb
# Lisez vos coordonnées
#
# Lit le champ X de l'objet chargé ou du caractère actuel.
#
# Integer — coordonnée X. Pour un objet inconnu, 0 est renvoyé. Zéro est aussi
# coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

SUB Main()
    # Le formulaire sans argument sélectionne self, le caractère actuel.
    # position contient la coordonnée X, et non serial.

    VAR position = UO.GetX()
    UO.Print('X: ' + STR(position))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le formulaire sans argument sélectionne self, le caractère actuel.
- position contient la coordonnée X, et non serial.

### Comparer avec le personnage sélectionné

```vb
# Comparer avec le personnage sélectionné
#
# Lit le champ X de l'objet chargé ou du caractère actuel.
#
# Integer — coordonnée X. Pour un objet inconnu, 0 est renvoyé. Zéro est aussi
# coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

SUB Main()
    # lasttarget doit pointer vers un personnage ou un objet chargé au sol.
    # delta - différence le long d'un axe. Ce n’est pas la longueur du parcours qui compte ; la valeur peut être
    # négatif.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetX(other) - UO.GetX()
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
# Lit le champ X de l'objet chargé ou du caractère actuel.
#
# Integer — coordonnée X. Pour un objet inconnu, 0 est renvoyé. Zéro est aussi
# coordonnée valide. Mesuré en cellules pour les objets du monde ; Ce ne sont pas des pixels d'écran.

SUB Main()
    # id="self" est une forme explicite de sélection de caractères. WAIT=500 millisecondes.
    # La comparaison montre uniquement la modification de l'axe X. Changer un autre axe ou tourner ici n'est pas
    # sont pris en compte.

    VAR before = UO.GetX('self')
    WAIT(500)
    VAR after = UO.GetX('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- id="self" est une forme explicite de sélection de caractères. WAIT=500 millisecondes.
- La comparaison montre uniquement la modification de l'axe X. Le changement d'un autre axe ou la rotation n'est pas pris en compte ici.

---

[ru](API-UO-GetX) · [en](API-UO-GetX-en) · [uk](API-UO-GetX-uk) · [de](API-UO-GetX-de) · [fr](API-UO-GetX-fr) · [it](API-UO-GetX-it) · [es](API-UO-GetX-es) · [zh-tw](API-UO-GetX-zh-tw) · [ja](API-UO-GetX-ja) · [ko](API-UO-GetX-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
