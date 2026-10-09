# List

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

List() crée une collection ordonnée de taille variable. Conservez l’objet dans une variable : items.Add est une méthode d’objet, pas une commande globale List.Add.

## Syntaxe exacte

```text
List() -> Object
List(source:Any) -> Object
```

## Paramètres

- `source` — source : absent, la collection est vide. List accepte un tableau ou List ; Dictionary accepte Dictionary. Le conteneur est copié, mais les références imbriquées restent partagées.

## Retour

La création renvoie Object:List. Item/index lit une valeur ; Count compte les éléments ; IndexOf renvoie une position depuis 0 ou -1. Contains/Remove renvoient 1=TRUE ou 0=FALSE. Add/Insert/Set/RemoveAt/Clear renvoient Unit ; ToArray, un nouvel Array.

## Comportement

- index / key : positions List numériques entières à partir de 0 ; Insert accepte aussi Count(). Les clés Dictionary sont du texte ou des nombres finis. Les nombres 1 et 1.0 partagent une clé, pas le texte "1".
- value : valeur Basic initialisée, y compris tableau ou collection. Unit ne peut être stocké. Égalité numérique, texte sensible à la casse, identité de référence pour tableaux/objets.
- fallback : Get renvoie ce secours si la clé est absente, sans insertion. Tous les arguments, y compris l’expression fallback, sont évalués avant l’appel.
- Add ajoute à la fin ; Insert insère avant la position ; Set/index remplace un élément existant ; Item/index le lit. Remove supprime la première valeur égale, RemoveAt une position, Clear tout le contenu.
- Contains vérifie la présence, IndexOf trouve la première occurrence. Un index négatif, fractionnaire, textuel ou hors limites produit une erreur interceptable sans mutation.
- For Each conserve l’ordre. ToArray crée un instantané superficiel : parcourez-le si vous modifiez la liste originale.
- Une mutation pendant le For Each direct, y compris Set, déclenche une erreur interceptable au pas suivant. Try/Finally se déroule normalement. Une mutation refusée conserve les données.
- Alias et arguments ByVal partagent la collection. Copies et instantanés ne dupliquent que le conteneur extérieur. ByRef indexé et affectation composée évaluent conteneur/clé une seule fois ; remplacer la variable ne redirige pas la réécriture.
- Ces données sont locales au script : les méthodes ne déplacent aucun objet de jeu et n’utilisent pas le réseau. Une pile enregistrée comme élément occupe une position.

### Fonctions internes : paramètres, état et implémentation réelle

La création de List et les méthodes à partir d'exemples sont analysées. Le constructeur copie le tableau d'entrée ou l'instantané List ; GetAt est utilisé par les lectures indexées ultérieures.

#### 1. BasicList

List() crée une liste ordonnée de longueur variable. Enregistrez l'objet résultant dans une variable : items.Add est une méthode objet ; il n'existe pas de commande globale distincte List.Add. index / key : la position List est une valeur numérique entière de 0 ; Insert autorise également Count(). Clé Dictionary - texte ou numéro final. Les valeurs numériques 1 et 1.0 sont une clé, la chaîne "1" en est une autre. value : valeur initialisée de Basic, y compris les tableaux et les collections imbriquées. Unit ne peut pas être stocké. Les valeurs numériques, le texte sensible à la casse ou l'identité des références de tableau/objet sont comparés. fallback : Get renvoie cette valeur s'il n'y a pas de clé, sans l'ajouter. Tous les arguments, y compris l'expression fallback, sont évalués avant l'appel de la méthode. Add ajoute à la fin ; Insert s'insère avant la position ; Set ou une entrée d'index remplace un élément existant. Item et l'index le lisent. Remove supprime la première valeur égale, RemoveAt supprime l'élément par position, Clear supprime tout le contenu. Contains vérifie la présence, IndexOf recherche la première correspondance. Un index négatif, fractionnaire, texte ou hors limites provoque une erreur détectable sans modifier la liste. For Each conserve l'ordre de la liste. ToArray crée une copie superficielle : parcourez-la si vous modifiez la liste d'origine en même temps. La modification de la collection pendant For Each lui-même, y compris Set, provoque une erreur détectable à l'étape suivante. Try/Finally se ferme correctement. Une modification échouée conserve les données d'origine. Les alias et arguments ByVal partagent une collection commune. Le constructeur de copie et les instantanés copient uniquement le conteneur externe. Le ByRef indexé et l'affectation composée évaluent le conteneur/la clé une fois ; le remplacement d'une variable ne redirige pas l'écriture. Il s'agit de données de script locales : les méthodes ne transfèrent pas d'éléments dans le jeu et n'accèdent pas au réseau. Une pile stockée par un élément occupe une position dans la liste.

```csharp
private static InjectionObject BasicList() => new ListObject();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicList`.

#### 2. BasicList

La méthode `BasicList` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private static InjectionObject BasicList(InjectionValue source) => new ListObject(source);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicList`.

#### 3. ListObject

La méthode `ListObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal ListObject() : base("List")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Insert", (Action<InjectionValue, InjectionValue>)Insert));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("Contains", (Func<InjectionValue, int>)Contains));
            Register(new NativeSubrutineDefinition("IndexOf", (Func<InjectionValue, int>)IndexOf));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("RemoveAt", (Action<InjectionValue>)RemoveAt));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue[]>)ToArray));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; fonction `ListObject`.

#### 4. ListObject

La méthode `ListObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. Les branches d'erreur lancent StatementFailedException : les conditions sont données dans le code.

```csharp
internal ListObject(InjectionValue source) : this()
        {
            InjectionValue[] values;
            if (source.Kind == InjectionValueKind.Array) values = source.Array;
            else if (source.Object is ListObject list) values = list.Snapshot();
            else throw new StatementFailedException("List(source) requires an array or a List.");
            foreach (var value in values) CollectionArguments.Value(value);
            items.AddRange(values);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; fonction `ListObject`.

#### 5. GetAt

La méthode `GetAt` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public InjectionValue GetAt(InjectionValue index)
        {
            lock (gate) return items[CollectionArguments.Index(index, items.Count)];
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; fonction `GetAt`.

#### 6. Snapshot

La méthode `Snapshot` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private InjectionValue[] Snapshot() { lock (gate) return items.ToArray(); }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; fonction `Snapshot`.

Résultat de la commande externe : Le constructeur renvoie Object:List. Item et la lecture de l'index renvoient la valeur stockée. Count - nombre d'éléments, IndexOf - position de 0 ou -1. Contains/Remove renvoie 1=TRUE ou 0=FALSE. Add/Insert/Set/RemoveAt/Clear renvoient Unit. ToArray-nouveau Array.


## Exemples

### Construire et additionner

```vb
# Construire et additionner
#
# List() crée une collection ordonnée de taille variable. Conservez l’objet dans une variable :
# items.Add est une méthode d’objet, pas une commande globale List.Add.
#
# La création renvoie Object:List. Item/index lit une valeur ; Count compte les éléments ;
# IndexOf renvoie une position depuis 0 ou -1. Contains/Remove renvoient 1=TRUE ou 0=FALSE.
# Add/Insert/Set/RemoveAt/Clear renvoient Unit ; ToArray, un nouvel Array.

Option Explicit On
Sub Main()
    # Add produit [3,7], Insert(1,5) produit [3,5,7], Set(0,2) produit [2,5,7]. For Each additionne
    # les trois valeurs. Main renvoie Integer 14.

    Var items = List()
    items.Add(3)
    items.Add(7)
    items.Insert(1, 5)
    items.Set(0, 2)
    Var total = 0
    For Each item In items
        total += item
    Next
    Return total
End Sub
```

**Explication des paramètres et du déroulement:**

- Add produit [3,7], Insert(1,5) produit [3,5,7], Set(0,2) produit [2,5,7]. For Each additionne les trois valeurs. Main renvoie Integer 14.

### Copies et instantané

```vb
# Copies et instantané
#
# List() crée une collection ordonnée de taille variable. Conservez l’objet dans une variable :
# items.Add est une méthode d’objet, pas une commande globale List.Add.
#
# La création renvoie Object:List. Item/index lit une valeur ; Count compte les éléments ;
# IndexOf renvoie une position depuis 0 ou -1. Contains/Remove renvoient 1=TRUE ou 0=FALSE.
# Add/Insert/Set/RemoveAt/Clear renvoient Unit ; ToArray, un nouvel Array.

Option Explicit On
Sub Main()
    # seed=[4,6]. copied et snapshot gardent ces valeurs. L’original devient [9,6] ; Remove(6)
    # renvoie TRUE=1, RemoveAt(0) le vide, Clear le laisse vide. Main renvoie 4*100+6*10+1+0,
    # Integer 461.

    Dim seed[1]
    seed[0] = 4
    seed[1] = 6
    Var items = List(seed)
    Var copied = List(items)
    Var snapshot = items.ToArray()
    items[0] = 9
    Var removed = items.Remove(6)
    items.RemoveAt(0)
    items.Clear()
    Return snapshot[0]*100 + copied[1]*10 + removed + items.Count()
End Sub
```

**Explication des paramètres et du déroulement:**

- seed=[4,6]. copied et snapshot gardent ces valeurs. L’original devient [9,6] ; Remove(6) renvoie TRUE=1, RemoveAt(0) le vide, Clear le laisse vide. Main renvoie 4*100+6*10+1+0, Integer 461.

### Recherche et ByRef

```vb
# Recherche et ByRef
#
# List() crée une collection ordonnée de taille variable. Conservez l’objet dans une variable :
# items.Add est une méthode d’objet, pas une commande globale List.Add.
#
# La création renvoie Object:List. Item/index lit une valeur ; Count compte les éléments ;
# IndexOf renvoie une position depuis 0 ou -1. Contains/Remove renvoient 1=TRUE ou 0=FALSE.
# Add/Insert/Set/RemoveAt/Clear renvoient Unit ; ToArray, un nouvel Array.

Option Explicit On
Function NextIndex(ByRef calls)
    calls += 1
    Return 0
End Function
Sub Bump(ByRef value)
    value += 1
End Sub
Sub Main()
    # NextIndex s’exécute une fois : calls=1, index 0. Bump passe 5 à 6. Contains(6)=TRUE,
    # IndexOf(6)=0, Item(0) renvoie 6. Main renvoie Integer 601.

    Var items = List()
    items.Add(5)
    Var calls = 0
    Bump(items[NextIndex(calls)])
    If items.Contains(6) AndAlso items.IndexOf(6) = 0 Then
        Return items.Item(0)*100 + calls
    End If
    Return -1
End Sub
```

**Explication des paramètres et du déroulement:**

- NextIndex s’exécute une fois : calls=1, index 0. Bump passe 5 à 6. Contains(6)=TRUE, IndexOf(6)=0, Item(0) renvoie 6. Main renvoie Integer 601.

---

[ru](API-List) · [en](API-List-en) · [uk](API-List-uk) · [de](API-List-de) · [fr](API-List-fr) · [it](API-List-it) · [es](API-List-es) · [zh-tw](API-List-zh-tw) · [ja](API-List-ja) · [ko](API-List-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
