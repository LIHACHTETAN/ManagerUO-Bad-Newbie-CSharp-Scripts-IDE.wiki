# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Dictionary() crée une collection clé → valeur. Appelez les méthodes sur l’objet retourné. Les clés numériques et textuelles diffèrent ; "ore" et "Ore" sont distinctes.

## Syntaxe exacte

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Paramètres

- `source` — source : absent, la collection est vide. List accepte un tableau ou List ; Dictionary accepte Dictionary. Le conteneur est copié, mais les références imbriquées restent partagées.

## Retour

La création renvoie Object:Dictionary. Item/index/Get renvoient une valeur ; Count compte les clés. ContainsKey/Remove renvoient 1=TRUE ou 0=FALSE. Add/Set/Clear renvoient Unit ; Keys/Values, de nouveaux Array. For Each donne des entrées : Key() renvoie la clé, Value() sa valeur.

## Comportement

- index / key : positions List numériques entières à partir de 0 ; Insert accepte aussi Count(). Les clés Dictionary sont du texte ou des nombres finis. Les nombres 1 et 1.0 partagent une clé, pas le texte "1".
- value : valeur Basic initialisée, y compris tableau ou collection. Unit ne peut être stocké. Égalité numérique, texte sensible à la casse, identité de référence pour tableaux/objets.
- fallback : Get renvoie ce secours si la clé est absente, sans insertion. Tous les arguments, y compris l’expression fallback, sont évalués avant l’appel.
- Add refuse un doublon sans écraser la valeur. Set/index crée ou remplace. Item/index exige une clé existante ; Get accepte un secours. Remove renvoie 0 pour une clé absente ; Clear vide le dictionnaire.
- NaN, infini, tableaux, objets et Unit ne sont pas des clés valides. L’ordre des clés est indéfini. Chaque entrée conserve sa paire, même après passage à l’itération suivante.
- Keys/Values créent des instantanés superficiels. Parcourez Keys() pour supprimer/remplacer ; parcourir directement le dictionnaire fournit des objets entrée.
- Une mutation pendant le For Each direct, y compris Set, déclenche une erreur interceptable au pas suivant. Try/Finally se déroule normalement. Une mutation refusée conserve les données.
- Alias et arguments ByVal partagent la collection. Copies et instantanés ne dupliquent que le conteneur extérieur. ByRef indexé et affectation composée évaluent conteneur/clé une seule fois ; remplacer la variable ne redirige pas la réécriture.
- Ces données sont locales au script : les méthodes ne déplacent aucun objet de jeu et n’utilisent pas le réseau. Une pile enregistrée comme élément occupe une position.

### Fonctions internes : paramètres, état et implémentation réelle

La création de Dictionary et les appels explicites ultérieurs aux méthodes objet à partir des exemples sont analysés. Le constructeur crée un dictionnaire vide ou copie les entrées ; Add et GetAt indexés sont effectués dans des opérations distinctes sur l'objet résultant.

#### 1. BasicDictionary

Dictionary() crée un dictionnaire clé → valeur. Les méthodes sont appelées sur l'objet reçu. Les touches numériques et textuelles sont différentes ; "ore" et "Ore" sont des clés différentes. index / key : la position List est une valeur numérique entière de 0 ; Insert autorise également Count(). Clé Dictionary - texte ou numéro final. Les numériques 1 et 1.0 sont une clé, la chaîne "1" en est une autre. value : valeur initialisée de Basic, y compris les tableaux et les collections imbriquées. Unit ne peut pas être stocké. Les valeurs numériques, le texte sensible à la casse ou l'identité des références de tableau/objet sont comparés. fallback : Get renvoie cette valeur s'il n'y a pas de clé, sans l'ajouter. Tous les arguments, y compris l'expression fallback, sont évalués avant l'appel de la méthode. Add n'écrase pas la clé existante, mais génère une erreur. Set et l'entrée clé ajoutent ou remplacent une valeur. Item/index nécessite une clé, Get autorise une valeur de repli. Remove renvoie 0 s'il n'y a pas de clé ; Clear efface le dictionnaire. NaN, infinity, tableaux, objets et Unit ne sont pas autorisés comme clés. L'ordre des clés n'est pas garanti. Chaque entrée de recherche stocke sa propre paire ; l'enregistrement enregistré n'est pas modifié lors de l'itération suivante. Les Keys/Values renvoient des copies superficielles. Pour supprimer/remplacer lors d'une itération, utilisez Keys(); For Each produit des objets d'enregistrement en utilisant le dictionnaire lui-même. La modification de la collection pendant For immédiat Each, y compris Set, provoque une erreur détectable à l'étape suivante. Try/Finally se ferme correctement. Une modification échouée conserve les données d'origine. Les alias et arguments ByVal partagent une collection commune. Le constructeur de copie et les instantanés copient uniquement le conteneur externe. Le ByRef indexé et l'affectation composée évaluent le conteneur/la clé une fois ; le remplacement d'une variable ne redirige pas l'écriture. Il s'agit de données de script locales : les méthodes ne transfèrent pas d'éléments dans le jeu et n'accèdent pas au réseau. Une pile stockée par un élément occupe une position dans la liste.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicDictionary`.

#### 2. BasicDictionary

La méthode `BasicDictionary` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicDictionary`.

#### 3. DictionaryObject

La méthode `DictionaryObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; fonction `DictionaryObject`.

#### 4. DictionaryObject

La méthode `DictionaryObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. Les branches d'erreur lancent StatementFailedException : les conditions sont données dans le code.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; fonction `DictionaryObject`.

#### 5. Add

La méthode `Add` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. Les branches d'erreur lancent StatementFailedException : les conditions sont données dans le code.

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; fonction `Add`.

#### 6. GetAt

La méthode `GetAt` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. Les branches d'erreur lancent StatementFailedException : les conditions sont données dans le code.

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; fonction `GetAt`.

Résultat de la commande externe : Le constructeur renvoie Object:Dictionary. Item, lecture de l'index et valeur de retour Get ; Count — nombre de clés. ContainsKey/Remove renvoie 1=TRUE ou 0=FALSE. Add/Set/Clear renvoient Unit ; Keys/Values-nouveau Array. For Each produit des enregistrements : Key() renvoie la clé, Value() renvoie la valeur.


## Exemples

### Types de clés et secours

```vb
# Types de clés et secours
#
# Dictionary() crée une collection clé → valeur. Appelez les méthodes sur l’objet retourné. Les
# clés numériques et textuelles diffèrent ; "ore" et "Ore" sont distinctes.
#
# La création renvoie Object:Dictionary. Item/index/Get renvoient une valeur ; Count compte les
# clés. ContainsKey/Remove renvoient 1=TRUE ou 0=FALSE. Add/Set/Clear renvoient Unit ;
# Keys/Values, de nouveaux Array. For Each donne des entrées : Key() renvoie la clé, Value() sa
# valeur.

Option Explicit On
Sub Main()
    # "ore" passe de 5 à 8. La clé numérique 1 contient 2, le texte "1" contient 3. Get("wood",7)
    # renvoie 7 sans insertion. Main renvoie 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Explication des paramètres et du déroulement:**

- "ore" passe de 5 à 8. La clé numérique 1 contient 2, le texte "1" contient 3. Get("wood",7) renvoie 7 sans insertion. Main renvoie 8*100+2*10+3+7, Integer 830.

### Entrées, instantanés et suppression

```vb
# Entrées, instantanés et suppression
#
# Dictionary() crée une collection clé → valeur. Appelez les méthodes sur l’objet retourné. Les
# clés numériques et textuelles diffèrent ; "ore" et "Ore" sont distinctes.
#
# La création renvoie Object:Dictionary. Item/index/Get renvoient une valeur ; Count compte les
# clés. ContainsKey/Remove renvoient 1=TRUE ou 0=FALSE. Add/Set/Clear renvoient Unit ;
# Keys/Values, de nouveaux Array. For Each donne des entrées : Key() renvoie la clé, Value() sa
# valeur.

Option Explicit On
Sub Main()
    # Les deux valeurs totalisent 5. Keys() permet de supprimer durant son parcours. copied garde
    # ore=2, snapshot garde deux valeurs. Après Clear, Count()=0. Main renvoie 5*100+2*10+2+0,
    # Integer 522.

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**Explication des paramètres et du déroulement:**

- Les deux valeurs totalisent 5. Keys() permet de supprimer durant son parcours. copied garde ore=2, snapshot garde deux valeurs. Après Clear, Count()=0. Main renvoie 5*100+2*10+2+0, Integer 522.

### Gérer une clé dupliquée

```vb
# Gérer une clé dupliquée
#
# Dictionary() crée une collection clé → valeur. Appelez les méthodes sur l’objet retourné. Les
# clés numériques et textuelles diffèrent ; "ore" et "Ore" sont distinctes.
#
# La création renvoie Object:Dictionary. Item/index/Get renvoient une valeur ; Count compte les
# clés. ContainsKey/Remove renvoient 1=TRUE ou 0=FALSE. Add/Set/Clear renvoient Unit ;
# Keys/Values, de nouveaux Array. For Each donne des entrées : Key() renvoie la clé, Value() sa
# valeur.

Option Explicit On
Sub Main()
    # Le premier Add stocke ore=4. Le second avec 7 lève une erreur ; Catch fixe caught=1. ore=4 est
    # préservé. Main renvoie 4*10+1, Integer 41.

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**Explication des paramètres et du déroulement:**

- Le premier Add stocke ore=4. Le second avec 7 lève une erreur ; Catch fixe caught=1. ore=4 est préservé. Main renvoie 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
