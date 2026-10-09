# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.

## Syntaxe exacte

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Paramètres

- `selector` — Uniquement sous la forme à un argument : la chaîne "lasttile", répétant le point enregistré.
- `type` — Carreau Graphic/type, 0..65535, pas serial. Zéro indique une cible de coordonnées sans graphiques spécifiés. Présenté sous forme de quatre arguments ; sous la forme x/y/z est égal à 0.
- `X` — Coordonnées mondiales X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `x` — Coordonnées mondiales X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `Y` — Coordonnées mondiales Y sur la carte actuelle, 0..65535.
- `y` — Coordonnées mondiales Y sur la carte actuelle, 0..65535.
- `Z` — La hauteur du point de jeu, pour le réseau target, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.
- `z` — La hauteur du point de jeu, pour le réseau target, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitTargetTile

Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.

Formulaires enregistrés :
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.

Fragment testé C# :
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetTile`.

#### 2. WaitTargetTile

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.

Fragment testé C# :
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetTile`.

#### 3. WaitTargetTile

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.

Fragment testé C# :
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitTargetTile`.

#### 4. LastTile

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

Fragment testé C# :
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `LastTile`.

#### 5. CancelNextTarget

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

Fragment testé C# :
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CancelNextTarget`.

#### 6. WaitTargetTile

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

Fragment testé C# :
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetTile`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Coordonnées sans graphic

```vb
# Coordonnées sans graphic
#
# Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # x=1445, y=1690, z=0 ; le type manquant est égal à 0.
    # C'est le but du monde. La commande ne déplace pas le personnage et ne place pas l'objet dans le gump.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Explication des paramètres et du déroulement:**

- x=1445, y=1690, z=0 ; le type manquant est égal à 0.
- C'est le but du monde. La commande ne déplace pas le personnage et ne place pas l'objet dans le gump.

### Indiquer explicitement la tuile graphic

```vb
# Indiquer explicitement la tuile graphic
#
# Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # type=0x0CCA - exemples de graphiques ; utilisez le vrai type de la tuile sélectionnée. x/y/z - son monde
    # poste.
    # Graphic et les coordonnées doivent décrire l'objet cartographique souhaité ; le serveur vérifie la validité de la cible.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Explication des paramètres et du déroulement:**

- type=0x0CCA - exemples de graphiques ; utilisez le vrai type de la tuile sélectionnée. x/y/z est sa position mondiale.
- Graphic et les coordonnées doivent décrire l'objet cartographique souhaité ; le serveur vérifie la validité de la cible.

### Répéter le point enregistré du dernier target

```vb
# Répéter le point enregistré du dernier target
#
# Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # selector permet uniquement à la chaîne lasttile de ne pas être sensible à la casse. Une autre chaîne ou un nombre dans
    # le formulaire à argument unique provoque une erreur.
    # Les derniers champs de la tuile dans TargetManager sont utilisés. Avant le premier choix ils peuvent être nuls :
    # Sélectionnez d’abord le point souhaité dans le jeu. Trois ou quatre arguments vous permettent de le définir explicitement.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Explication des paramètres et du déroulement:**

- selector permet uniquement à la chaîne lasttile de ne pas être sensible à la casse. Une autre chaîne ou un autre nombre sous forme d'un seul argument provoque une erreur.
- Les derniers champs de la tuile dans TargetManager sont utilisés. Avant le premier choix, ils peuvent être nuls : sélectionnez d'abord le point souhaité dans le jeu. Trois ou quatre arguments vous permettent de le définir explicitement.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
