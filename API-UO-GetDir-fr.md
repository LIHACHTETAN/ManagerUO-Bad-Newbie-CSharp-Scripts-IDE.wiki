# UO.GetDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la direction du caractère à partir du modèle client.

## Syntaxe exacte

```text
UO.GetDir() -> Integer
UO.GetDir(id:Integer) -> Integer
UO.GetDir(id:String) -> Integer
```

## Paramètres

- `id` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : numéro serial/chaîne hex, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Vérifiez UO.Exists avant de lire un autre objet ; un nom inconnu n'ouvre pas la portée.

## Retour

Integer - Direction mobile sans bit de fonctionnement : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour le mobile inconnu, le retour est 0, ce qui signifie également le nord.

## Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetDir

Lit la direction du caractère à partir du modèle client. Les données locales déjà reçues sont lues. La requête n'ouvre pas status et ne force pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels. Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

```csharp
public int GetDir() => GetDir("self");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDir`.

#### 2. GetDir

La méthode `GetDir` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetDir(string id) => GetDir(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDir`.

#### 3. GetDir

La méthode `GetDir` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetDir` sont appelés.

```csharp
public int GetDir(int id) => bridge.GetDir(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetDir`.

#### 4. GetDir

La méthode `GetDir` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetDir`.

Résultat de la commande externe : Integer - sens mobile sans bit de fonctionnement : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour le mobile inconnu, le retour est 0, ce qui signifie également le nord.


## Exemples

### Affichez la valeur actuelle de votre personnage

```vb
# Affichez la valeur actuelle de votre personnage
#
# Lit la direction du caractère à partir du modèle client.
#
# Integer - Direction mobile sans bit de fonctionnement : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W,
# 7=NW. Pour le mobile inconnu, le retour est 0, ce qui signifie également le nord.

SUB Main()
    # L'appel sans arguments fait référence à self. La direction du personnage est enregistrée dans
    # value.
    # STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

    # L'appel sans arguments fait référence à self. La direction du personnage est enregistrée dans value.
    VAR value = UO.GetDir()
    UO.Print('GetDir: ' + STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel sans arguments fait référence à self. La direction du personnage est enregistrée dans value.
- STR convertit le nombre pour la sortie et ne change pas la signification du résultat.

### Utiliser la valeur dans la validation des applications

```vb
# Utiliser la valeur dans la validation des applications
#
# Lit la direction du caractère à partir du modèle client.
#
# Integer - Direction mobile sans bit de fonctionnement : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W,
# 7=NW. Pour le mobile inconnu, le retour est 0, ce qui signifie également le nord.

SUB Main()
    # La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le
    # calcul ou la condition affichée.
    # Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites
    # client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

    # La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
    VAR value = UO.GetDir()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

### Lire la propriété de l'objet sélectionné

```vb
# Lire la propriété de l'objet sélectionné
#
# Lit la direction du caractère à partir du modèle client.
#
# Integer - Direction mobile sans bit de fonctionnement : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W,
# 7=NW. Pour le mobile inconnu, le retour est 0, ce qui signifie également le nord.

SUB Main()
    # L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client.
    # Graphic/type n’est pas transmis ici.
    # Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les
    # coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point
    # mondial.

    # L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n’est pas transmis ici.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDir('lasttarget')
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

[ru](API-UO-GetDir) · [en](API-UO-GetDir-en) · [uk](API-UO-GetDir-uk) · [de](API-UO-GetDir-de) · [fr](API-UO-GetDir-fr) · [it](API-UO-GetDir-it) · [es](API-UO-GetDir-es) · [zh-tw](API-UO-GetDir-zh-tw) · [ja](API-UO-GetDir-ja) · [ko](API-UO-GetDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
