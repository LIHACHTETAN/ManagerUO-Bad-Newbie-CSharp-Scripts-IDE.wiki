# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la réputation du personnage à partir du modèle client.

## Syntaxe exacte

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## Paramètres

- `id` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : numéro serial/chaîne hex, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Vérifiez UO.Exists avant de lire un autre objet ; un nom inconnu n'ouvre pas la portée.
- `ObjID` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : numéro serial/chaîne hex, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Vérifiez UO.Exists avant de lire un autre objet ; un nom inconnu n'ouvre pas la portée.

## Retour

Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Il s'agit d'un code d'état, et non de hue, karma ou fame. Inconnu mobile donne 0.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. RegisterCharacterGetterAliases

Lit la réputation du personnage à partir du modèle client. Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels. Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

La méthode `GetNotoriety` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetNotoriety`.

#### 3. GetNotoriety

La méthode `GetNotoriety` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetNotoriety` sont appelés.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

La méthode `ExecuteClientApiCompatibility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetNotoriety` sont appelés.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

La méthode `GetNotoriety` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetNotoriety`.

Résultat de la commande externe : Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Il s'agit d'un code d'état, et non de hue, karma ou fame. Inconnu mobile donne 0.


## Exemples

### Affichez la valeur actuelle de votre personnage

```vb
# Affichez la valeur actuelle de votre personnage
#
# Lit la réputation du personnage à partir du modèle client.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Il s'agit d'un code d'état, et non de hue, karma ou fame. Inconnu mobile donne
# 0.

SUB Main()
    # L'appel sans arguments fait référence à self. La réputation du personnage est enregistrée dans
    # value.
    # STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

    # L'appel sans arguments fait référence à self. La réputation du personnage est enregistrée dans value.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel sans arguments fait référence à self. La réputation du personnage est enregistrée dans value.
- STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

### Utiliser la valeur dans la validation des applications

```vb
# Utiliser la valeur dans la validation des applications
#
# Lit la réputation du personnage à partir du modèle client.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Il s'agit d'un code d'état, et non de hue, karma ou fame. Inconnu mobile donne
# 0.

SUB Main()
    # La valeur est lue une fois sans aucun argument. La réputation du personnage est utilisée dans
    # le calcul ou la condition affichée.
    # Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites
    # client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

    # La valeur est lue une fois sans aucun argument. La réputation du personnage est utilisée dans le calcul ou la condition affichée.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur est lue une fois sans aucun argument. La réputation du personnage est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

### Lire la propriété de l'objet sélectionné

```vb
# Lire la propriété de l'objet sélectionné
#
# Lit la réputation du personnage à partir du modèle client.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Il s'agit d'un code d'état, et non de hue, karma ou fame. Inconnu mobile donne
# 0.

SUB Main()
    # L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client.
    # Graphic/type n’est pas transmis ici.
    # Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les
    # coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point
    # mondial.

    # L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n’est pas transmis ici.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n’est pas transmis ici.
- Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point mondial.

---

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
