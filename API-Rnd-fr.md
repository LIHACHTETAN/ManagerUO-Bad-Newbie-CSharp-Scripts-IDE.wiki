# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie une fraction pseudo-aléatoire avec contrôle de séquence.

## Syntaxe exacte

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## Paramètres

- `seedMode` — Numéro facultatif. >0 ou absence - le numéro suivant ; 0 - répéter le dernier (le crée au premier appel) ; <0 - réinitialise la séquence en utilisant cette valeur et renvoie son premier numéro.

## Retour

Decimal dans le demi-intervalle [0,1) : 0 est acceptable, 1 n'est pas renvoyé. Il ne s’agit pas d’un tout aléatoire. La séquence appartient au runtime actuel et n'est pas destinée à la cryptographie.

## Comportement

- Une valeur négative réinitialise le générateur à chaque fois. Pour continuer après Rnd(-123), appelez à nouveau Rnd() ou Rnd(1), plutôt que Rnd(-123).
- Pour les entiers compris dans la plage inclusive, utilisez Random(min,max).

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BasicRnd

Renvoie une fraction pseudo-aléatoire avec contrôle de séquence. Une valeur négative réinitialise le générateur à chaque fois. Pour continuer après Rnd(-123), appelez à nouveau Rnd() ou Rnd(1), plutôt que Rnd(-123). Pour les entiers compris dans la plage inclusive, utilisez Random(min,max).

```csharp
private double BasicRnd() => BasicRnd(1d);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicRnd`.

#### 2. BasicRnd

La méthode `BasicRnd` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicRnd`.

#### 3. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

#### 4. Register

La méthode `Register` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : Decimal dans le demi-intervalle [0,1) : 0 est acceptable, 1 n'est pas renvoyé. Il ne s’agit pas d’un tout aléatoire. La séquence appartient au runtime actuel et n'est pas destinée à la cryptographie.


## Exemples

### Nouvelle fraction aléatoire

```vb
# Nouvelle fraction aléatoire
#
# Renvoie une fraction pseudo-aléatoire avec contrôle de séquence.
#
# Decimal dans le demi-intervalle [0,1) : 0 est acceptable, 1 n'est pas renvoyé. Il ne s’agit
# pas d’un tout aléatoire. La séquence appartient au runtime actuel et n'est pas destinée à la
# cryptographie.

SUB Main()
    # Il n'y a pas d'argument : l'élément suivant de la séquence est pris.
    # Le résultat n'est pas inférieur à 0 et strictement inférieur à 1.

    # Il n'y a pas d'argument : l'élément suivant de la séquence est pris.
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'argument : l'élément suivant de la séquence est pris.
- Le résultat n'est pas inférieur à 0 et strictement inférieur à 1.

### Répéter le dernier résultat

```vb
# Répéter le dernier résultat
#
# Renvoie une fraction pseudo-aléatoire avec contrôle de séquence.
#
# Decimal dans le demi-intervalle [0,1) : 0 est acceptable, 1 n'est pas renvoyé. Il ne s’agit
# pas d’un tout aléatoire. La séquence appartient au runtime actuel et n'est pas destinée à la
# cryptographie.

SUB Main()
    # seedMode=0 répète le résultat déjà créé.
    # La comparaison donnera 1 si entre ces lignes il n'y a pas eu d'autre appel à Rnd dans le même
    # runtime.

    # seedMode=0 répète le résultat déjà créé.
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**Explication des paramètres et du déroulement:**

- seedMode=0 répète le résultat déjà créé.
- La comparaison donnera 1 si entre ces lignes il n'y a pas eu d'autre appel à Rnd dans le même runtime.

### Séquence jouable

```vb
# Séquence jouable
#
# Renvoie une fraction pseudo-aléatoire avec contrôle de séquence.
#
# Decimal dans le demi-intervalle [0,1) : 0 est acceptable, 1 n'est pas renvoyé. Il ne s’agit
# pas d’un tout aléatoire. La séquence appartient au runtime actuel et n'est pas destinée à la
# cryptographie.

SUB Main()
    # -123 réinitialise la séquence ; un appel sans argument le poursuit.
    # Le premier et repeated coïncideront. Une réinitialisation répétée ne produit pas second.

    # -123 réinitialise la séquence ; un appel sans argument le poursuit.
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**Explication des paramètres et du déroulement:**

- -123 réinitialise la séquence ; un appel sans argument le poursuit.
- Le premier et repeated coïncideront. Une réinitialisation répétée ne produit pas second.

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
