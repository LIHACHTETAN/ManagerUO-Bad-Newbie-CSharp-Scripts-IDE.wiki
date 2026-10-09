# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et n'attaque pas la cible trouvée.

## Syntaxe exacte

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## Paramètres

- `type` — Un graphic d'un élément ou un body d'un caractère : un entier ou une chaîne numérique. 0x0EED - or ; 0x0190 (400) - homme humain ; 0x0191 (401) - femme humaine. Un type 0x0190 n'inclut pas le 0x0191. Pour une liste de caractères des deux sexes, utilisez GetMobiles avec body="0x0190|0x0191" ; le masque n'est pas passé à cet unique argument FindType. Une valeur négative ou 0xFFFF supprime le filtre de type.
- `color` — Hue/color : entier ou chaîne numérique. -1 ou 0xFFFF signifie n'importe quelle couleur ; 0 - spécifiquement hue 0. Caractéristique du formulaire à deux arguments : les lignes "ground", "backpack", "my" en deuxième position sélectionnent la zone de recherche au lieu de la couleur. "my" permet de contourner les sous-conteneurs chargés.
- `container` — Zone de recherche : "ground" – le monde, "backpack" – le niveau supérieur de votre sac à dos, "my" – un sac à dos avec des sous-conteneurs chargés sous une forme courte ; Vous pouvez également transmettre serial du conteneur ou le nom de l'objet enregistré. Les conteneurs ne s'ouvrent pas automatiquement. Les formes étendues 7 à 14 des arguments parcourent directement le contenu du conteneur donné et n'ont pas l'indicateur recursive.
- `range` — Le quatrième argument de la forme à quatre arguments : la distance en cellules. Une valeur négative utilise le paramètre général FindDistance ; 0 ne laisse que les correspondances sur la même cellule. Pour un article dans un conteneur, la position du conteneur dans le monde est prise en compte.
- `distance` — Distance dans les cellules à la position 4 sous la forme de cinq arguments. -1 utilise FindDistance ; le nombre 0 et supérieur fixe une limite explicite. Il s'agit du rayon de recherche et non de la longueur de l'itinéraire.
- `recursive` — UNIQUEMENT le cinquième argument sous la forme de cinq arguments : 1/TRUE - recherche également dans les sous-conteneurs chargés, 0/FALSE - uniquement le niveau supérieur. Ce n'est pas notoriety. Le passage à la forme à six arguments modifie la signification de la position 5.
- `notoriety` — Positionnez 5 dans les formes d’argument 6 – 14. Réputation des personnages : 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. Vous pouvez transmettre un nombre, une chaîne "3|6" ou un tableau de valeurs. -1, 0xFFFF ou "any" désactive le filtre. Lorsque le filtre est actif, les articles sont exclus : ils n'ont pas notoriety.
- `nearest` — Position 6 : 1/TRUE - choisissez le caractère approprié le plus proche et, sous la forme étendue, 7–14 - le candidat le plus proche de tout type autorisé ; si la distance est égale, serial est utilisé. 0/FALSE conserve l'ordre de recherche. Dans la forme à six arguments, l'ordre normal de recherche d'éléments est utilisé lors de la recherche d'éléments.
- `maxZ` — Position 7 : dénivelé absolu maximum de Z avec son propre caractère. 0 - la même hauteur ; -1 prend FindVertical. Pour les articles à l’intérieur d’un conteneur, la hauteur du conteneur est vérifiée. Ce n'est pas un numéro d'étage.
- `mobileOnly` — Position 8 : 1/TRUE - ne laissez que les personnages et les monstres ; 0/FALSE - autorise également les éléments. S'il n'y a pas d'argument, FALSE.
- `itemOnly` — Position 9 : 1/TRUE - ne laisser que les éléments ; 0/FALSE - autorise également les caractères. S'il manque, FALSE. mobileOnly=TRUE et itemOnly=TRUE simultanés donnent un résultat vide.
- `includeIgnored` — Position 10 : 1/TRUE - autoriser les objets de IgnoreList ; 0/FALSE - excluez-les. FALSE par défaut. La commande IgnoreList elle-même ne change pas.
- `includeSelf` — Position 11 : 1/TRUE - autorisez votre propre personnage parmi les candidats mobile ; 0/FALSE - supprimer. FALSE par défaut. N'affecte pas les articles.
- `aliveOnly` — Position 12 : 1/TRUE - exclure les caractères morts ; 0/FALSE - autorise les deux états. FALSE par défaut. Ce filtre ne vérifie pas la santé des éléments.
- `visibleOnly` — Position 13 : 1/TRUE - nécessite un contrôle positif de IsVisible ; 0/FALSE - ne l'utilisez pas. FALSE par défaut. La commande ne fonctionne toujours qu'avec les objets connus du client.
- `nameMask` — Position 14 : partie texte du nom, insensible à la casse. La chaîne "orc|troll" autorise l'une ou l'autre des deux correspondances ; les délimiteurs peuvent également être des virgules et des points-virgules. Une chaîne vide, "any" ou "-1" supprime le filtre. Il s'agit d'une recherche de sous-chaîne, pas d'une expression régulière ou d'un masque avec *. Si l'argument est manquant, le filtre est désactivé.

## Retour

String : par exemple "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le nombre d'étapes pour y accéder.

## Comportement

- Il existe des formulaires avec des arguments 1 – 14, mais il ne s'agit pas d'une longue signature avec des paramètres arbitrairement ignorés. Sélectionnez la ligne de syntaxe exacte ; les arguments sont transmis de manière positionnelle.
- Les formulaires 1 à 5 utilisent la recherche normale et mettent à jour la liste FindItem/FindCount/résultats. Pour les formulaires 6 à 14, utilisez directement la chaîne renvoyée : le filtrage des caractères est effectué de manière distincte et ne promet pas de mettre à jour ces valeurs partagées.
- Pour les formes courtes, par défaut la recherche se fait dans le monde, n'importe quelle couleur, distance FindDistance, sans récursion. La ligne "my" est une forme courte spéciale pour un sac à dos avec sous-conteneurs.
- La forme à six arguments recherche d’abord un caractère correspondant ; En l'absence du filtre notoriety et d'un personnage adapté, la recherche d'objets est possible. Les formulaires 7 à 14 combinent les candidats autorisés et appliquent des filtres supplémentaires.
- Le passage de cinq à six arguments est particulièrement important : recursive devient notoriety et nearest devient le sixième argument. La valeur 1 à la position 5 signifie alors innocent, et non un parcours récursif.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. FindType

Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et n'attaque pas la cible trouvée. Il existe des formulaires avec des arguments 1 – 14, mais il ne s'agit pas d'une longue signature avec des paramètres ignorés de manière aléatoire. Sélectionnez la ligne de syntaxe exacte ; les arguments sont transmis de manière positionnelle. Les formulaires 1 à 5 utilisent la recherche normale et mettent à jour la liste FindItem/FindCount/résultats. Pour les formulaires 6 à 14, utilisez directement la chaîne renvoyée : le filtrage des caractères est effectué de manière distincte et ne promet pas de mettre à jour ces valeurs partagées. Pour les formes courtes, par défaut la recherche se fait dans le monde, n'importe quelle couleur, distance FindDistance, sans récursion. La ligne "my" est une forme courte spéciale pour un sac à dos avec sous-conteneurs. La forme à six arguments recherche d’abord un caractère correspondant ; En l'absence du filtre notoriety et d'un personnage adapté, la recherche d'objets est possible. Les formulaires 7 à 14 combinent les candidats autorisés et appliquent des filtres supplémentaires. Le changement du nombre d'arguments de cinq à six est particulièrement important : recursive est remplacé par notoriety, et nearest devient le sixième argument. La valeur 1 à la position 5 signifie alors innocent, et non un parcours récursif.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 2. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 3. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 4. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `FindType` sont appelés.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 5. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 6. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 7. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 8. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 9. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `FindType` sont appelés.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 10. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `FindType` sont appelés.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 11. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 12. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `FindType` sont appelés.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `FindType`.

#### 13. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 14. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 15. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 16. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 17. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 18. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 19. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 20. FindType

La méthode `FindType` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. L'état de `IgnoreTypeLists`, `SelectedIgnoreList` est lu ou modifié.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `FindType`.

Résultat de la commande externe : String : par exemple, "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le nombre d'étapes pour y accéder.


## Exemples

### Trouvez de l'or au niveau supérieur du sac à dos et traitez le manque de résultat

```vb
# Trouvez de l'or au niveau supérieur du sac à dos et traitez le manque de résultat
#
# Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez
# effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le
# résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune
# correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et
# n'attaque pas la cible trouvée.
#
# String : par exemple "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le
# comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le
# nombre d'étapes pour y accéder.

SUB Main()
    # 1 : type=0x0EED - à la recherche d'or.
    # 2 : color=-1 - n'importe quel hue.
    # 3 : container="backpack" - uniquement le contenu direct de votre sac à dos.
    # gold reçoit la chaîne serial. Le contrôle gold="" sépare l'absence d'un objet de l'objet
    # trouvé. Info(gold) affiche des informations ; l'or ne bouge pas.

    # 1 : type=0x0EED - à la recherche d'or.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 : type=0x0EED - à la recherche d'or.
- 2 : color=-1 - n'importe quel hue.
- 3 : container="backpack" - uniquement le contenu direct de votre sac à dos.
- gold reçoit la chaîne serial. Le contrôle gold="" sépare l'absence d'un objet de l'objet trouvé. Info(gold) affiche des informations ; l'or ne bouge pas.

### Rechercher de manière récursive un article dans des sacs à dos chargés

```vb
# Rechercher de manière récursive un article dans des sacs à dos chargés
#
# Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez
# effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le
# résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune
# correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et
# n'attaque pas la cible trouvée.
#
# String : par exemple "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le
# comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le
# nombre d'étapes pour y accéder.

SUB Main()
    # 1 : wantedType contient graphic 0x0EED.
    # 2 : -1 supprime le filtre de couleur.
    # 3 : "backpack" sélectionne le conteneur racine.
    # 4 : -1 utilise le FindDistance actuel.
    # 5 : recursive=1 permet la traversée des sous-conteneurs ; il s'agit d'une forme à cinq
    # arguments. Le contenu d'un sac fermé que le serveur n'a pas encore envoyé n'est pas chargé de
    # cette façon.
    # AddObject enregistre le serial trouvé sous le nom found_gold uniquement après avoir vérifié le
    # résultat.

    # 1 : wantedType contient graphic 0x0EED.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 : wantedType contient graphic 0x0EED.
- 2 : -1 supprime le filtre de couleur.
- 3 : "backpack" sélectionne le conteneur racine.
- 4 : -1 utilise le FindDistance actuel.
- 5 : recursive=1 permet la traversée des sous-conteneurs ; il s'agit d'une forme à cinq arguments. Le contenu d'un sac fermé que le serveur n'a pas encore envoyé n'est pas chargé de cette façon.
- AddObject enregistre le serial trouvé sous le nom found_gold uniquement après avoir vérifié le résultat.

### Trouvez le personnage le plus proche avec l'une des deux réputations

```vb
# Trouvez le personnage le plus proche avec l'une des deux réputations
#
# Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez
# effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le
# résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune
# correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et
# n'attaque pas la cible trouvée.
#
# String : par exemple "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le
# comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le
# nombre d'étapes pour y accéder.

SUB Main()
    # 1 : body=-1 autorise tout body.
    # 2 : color=-1 autorise n’importe quelle couleur.
    # 3 : "ground" signifie objets du monde chargés.
    # 4 : radius=10 limite la distance à dix cellules.
    # 5 : reputation="3|6" - attackable ou murderer. Il s'agit de notoriety et non de recursive.
    # 6 : nearest=1 vous demande de choisir le plus proche. Le filtre de réputation exclut les
    # éléments. L'exemple affiche uniquement des informations et n'attaque pas la cible.

    # 1 : body=-1 autorise tout body.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 : body=-1 autorise tout body.
- 2 : color=-1 autorise n’importe quelle couleur.
- 3 : "ground" signifie objets du monde chargés.
- 4 : radius=10 limite la distance à dix cellules.
- 5 : reputation="3|6" - attackable ou murderer. Il s'agit de notoriety et non de recursive.
- 6 : nearest=1 vous demande de choisir le plus proche. Le filtre de réputation exclut les éléments. L'exemple affiche uniquement des informations et n'attaque pas la cible.

### Les quatorze paramètres : une foule vivante et visible avec un nom approprié

```vb
# Les quatorze paramètres : une foule vivante et visible avec un nom approprié
#
# Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez
# effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le
# résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune
# correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et
# n'attaque pas la cible trouvée.
#
# String : par exemple "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le
# comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le
# nombre d'étapes pour y accéder.

SUB Main()
    # 1 body=-1 et 2 hue=-1 ne limitent pas le type et la couleur.
    # 3 scope="ground" - recherche dans le monde ; 4 radius=5 - pas plus de cinq cellules.
    # 5 reputation=-1 autorise n'importe quel notoriety ; 6 nearest=1 choisit le plus proche.
    # 7 maxZ=16 permet une différence de hauteur absolue allant jusqu'à des unités 16.
    # 8 mobileOnly=1 exclut les éléments ; 9 itemOnly=0 n'interdit pas les foules.
    # 10 includeIgnored=0 conserve l'effet de IgnoreList.
    # 11 includeSelf=0 exclut son personnage.
    # 12 aliveOnly=1 et 13 visibleOnly=1 laissent les candidats visibles en vie.
    # 14 names="orc|troll" nécessite la sous-chaîne orc ou troll dans un nom déjà connu du client.
    # Tous les filtres doivent être exécutés simultanément.

    # 1 body=-1 et 2 hue=-1 ne limitent pas le type et la couleur.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 body=-1 et 2 hue=-1 ne limitent pas le type et la couleur.
- 3 scope="ground" - recherche dans le monde ; 4 radius=5 - pas plus de cinq cellules.
- 5 reputation=-1 autorise n'importe quel notoriety ; 6 nearest=1 choisit le plus proche.
- 7 maxZ=16 permet une différence de hauteur absolue allant jusqu'à des unités 16.
- 8 mobileOnly=1 exclut les éléments ; 9 itemOnly=0 n'interdit pas les foules.
- 10 includeIgnored=0 conserve l'effet de IgnoreList.
- 11 includeSelf=0 exclut son personnage.
- 12 aliveOnly=1 et 13 visibleOnly=1 laissent les candidats visibles en vie.
- 14 names="orc|troll" nécessite la sous-chaîne orc ou troll dans un nom déjà connu du client. Tous les filtres doivent être exécutés simultanément.

### Forme abrégée de recherche de sac à dos

```vb
# Forme abrégée de recherche de sac à dos
#
# Recherche parmi les éléments et personnages déjà téléchargés par le client. Vous pouvez
# effectuer une recherche par type, couleur, conteneur, distance et filtres supplémentaires. Le
# résultat est la chaîne hex serial de l'objet sélectionné ; une chaîne vide signifie aucune
# correspondance. L'équipe elle-même n'ouvre pas les conteneurs, ne ramasse pas d'objet et
# n'attaque pas la cible trouvée.
#
# String : par exemple "0x40001234". Si rien n'est trouvé - "". Vérifiez le résultat en le
# comparant avec une chaîne vide. Ne le confondez pas avec le nombre d'objets trouvés ou le
# nombre d'étapes pour y accéder.

SUB Main()
    # 1 wantedType=0x0EED - or.
    # 2 "my" est une chaîne spéciale à deux arguments : sélectionne un sac à dos, active la
    # récursivité et n'importe quelle couleur. Ici, le deuxième argument n'est pas hue.
    # Pour le niveau supérieur, passez "backpack" au lieu de "my" ; pour le monde - "ground". Le
    # numéro en deuxième position, au contraire, sera un filtre de couleur.

    # 1 wantedType=0x0EED - or.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 wantedType=0x0EED - or.
- 2 "my" est une chaîne spéciale à deux arguments : sélectionne un sac à dos, active la récursivité et n'importe quelle couleur. Ici, le deuxième argument n'est pas hue.
- Pour le niveau supérieur, passez "backpack" au lieu de "my" ; pour le monde - "ground". Le numéro en deuxième position, au contraire, sera un filtre de couleur.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
