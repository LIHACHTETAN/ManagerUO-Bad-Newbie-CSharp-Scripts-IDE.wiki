# UO.Random

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Choisit un entier pseudo-aléatoire. Random(min,max) inclut les deux bornes ; l’ancienne forme Random(max) exclut la borne supérieure.

## Syntaxe exacte

```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

## Paramètres

- `min` — Borne inférieure, uniquement avec deux arguments. Entier signé sur 32 bits, de -2147483648 à 2147483647 ; doit être <= max.
- `max` — Deux arguments : borne supérieure incluse, tout Integer signé. Un argument : borne supérieure exclue, 0..2147483647. Random(0) renvoie 0.

## Retour

Integer — un nombre choisi, pas un booléen ni un serial. Deux arguments : min <= résultat <= max. Un argument positif : 0 <= résultat < max. Les répétitions sont possibles.

## Comportement

- Aucune forme sans argument. Des bornes égales donnent cette valeur. Des bornes inversées ou un argument unique négatif provoquent une erreur de script ; elles ne sont pas permutées.
- Toute la plage signée sur 32 bits est prise en charge sans débordement de max+1. Pour des fractions discrètes, divisez des entiers : Random(0,100)/100.0.
- Le générateur appartient au runtime du script ; les appels simultanés sont synchronisés. Aucun paramètre seed ; cette fonction diffère de BASIC Rnd. Mémorisez le résultat pour le réutiliser.
- L’appel est local : aucune attente, aucun déplacement ni paquet réseau. Vérifiez les coordonnées tirées au sort ; Random(0)=0 ne fournit pas d’indice valide à un tableau vide.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Random

Renvoie un entier aléatoire. Le nouveau formulaire UO.Random(min, max) sélectionne le nombre DE min À max inclus. La forme précédente UO.Random(max) est conservée : elle sélectionne de 0 à max−1. Le résultat peut être stocké dans une variable et utilisé comme délai, coordonnée, index ou condition.

Formulaires enregistrés :
```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```

Exactement deux formulaires sont pris en charge : UO.Random(max) et UO.Random(min, max). Un appel sans arguments n'est pas enregistré. Pour une plage « de et vers », utilisez deux arguments.

Fragment testé C# :
```csharp
public int Random(int max)
        {
            lock (randomSync) return random.Next(max);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Random`.

#### 2. Random

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Random(5, 5) renvoie toujours 5. Random(10, 1) signale une erreur de plage : les limites ne sont pas échangées silencieusement. Random(-10, -1) est correct car −10 est inférieur à −1.

Fragment testé C# :
```csharp
public int Random(int min, int max)
        {
            if (min > max)
                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");
            if (min == max) return min;
            long count = (long)max - min + 1;
            lock (randomSync)
            {
                if (count <= int.MaxValue)
                    return (int)(min + (long)random.Next((int)count));

                // Inclusive Int32.MaxValue and the full signed range must not
                // overflow. Rejection avoids modulo bias; reuse the four bytes.
                const ulong domain = 1UL << 32;
                ulong limit = domain - domain % (ulong)count;
                uint sample;
                do
                {
                    random.NextBytes(randomRangeBytes);
                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);
                } while (sample >= limit);
                return (int)(min + (long)(sample % (ulong)count));
            }
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Random`.

Integer est un entier pseudo-aléatoire. Avec deux arguments min ≤ résultat ≤ max ; les deux frontières peuvent tomber. Avec un argument positif, 0 ≤ résultat < max. La répétition d'un numéro tiré précédemment est acceptable : l'équipe ne sélectionne pas de numéros sans répétitions.


## Exemples

### Lancer un dé

```vb
# Lancer un dé
#
# Choisit un entier pseudo-aléatoire. Random(min,max) inclut les deux bornes ; l’ancienne forme
# Random(max) exclut la borne supérieure.
#
# Integer — un nombre choisi, pas un booléen ni un serial. Deux arguments : min <= résultat <=
# max. Un argument positif : 0 <= résultat < max. Les répétitions sont possibles.

SUB Main()
    # min=1 et max=6 incluent les six valeurs. roll conserve un tirage ; STR le convertit en texte.
    # Un autre appel peut donner la même valeur.

    VAR roll = UO.Random(1, 6)
    UO.Print(STR(roll))
END SUB
```

**Explication des paramètres et du déroulement:**

- min=1 et max=6 incluent les six valeurs. roll conserve un tirage ; STR le convertit en texte. Un autre appel peut donner la même valeur.

### Attendre un délai aléatoire

```vb
# Attendre un délai aléatoire
#
# Choisit un entier pseudo-aléatoire. Random(min,max) inclut les deux bornes ; l’ancienne forme
# Random(max) exclut la borne supérieure.
#
# Integer — un nombre choisi, pas un booléen ni un serial. Deux arguments : min <= résultat <=
# max. Un argument positif : 0 <= résultat < max. Les répétitions sont possibles.

SUB Main()
    # min=350 et max=700 sont des millisecondes inclusives. Random calcule delay ; UO.Wait(delay)
    # attend. Respectez le délai minimal requis par le serveur.

    VAR delay = UO.Random(350, 700)
    UO.Print(STR(delay))
    UO.Wait(delay)
END SUB
```

**Explication des paramètres et du déroulement:**

- min=350 et max=700 sont des millisecondes inclusives. Random calcule delay ; UO.Wait(delay) attend. Respectez le délai minimal requis par le serveur.

### Indices historiques et bornes égales

```vb
# Indices historiques et bornes égales
#
# Choisit un entier pseudo-aléatoire. Random(min,max) inclut les deux bornes ; l’ancienne forme
# Random(max) exclut la borne supérieure.
#
# Integer — un nombre choisi, pas un booléen ni un serial. Deux arguments : min <= résultat <=
# max. Un argument positif : 0 <= résultat < max. Les répétitions sont possibles.

SUB Main()
    # Random(10) donne 0..9, jamais 10. Random(7,7) donne toujours 7. Random(-2,2) peut donner
    # -2,-1,0,1,2. Chaque expression effectue un tirage distinct.

    VAR index = UO.Random(10)
    VAR fixedValue = UO.Random(7, 7)
    VAR offset = UO.Random(-2, 2)
    UO.Print(STR(index) + ', ' + STR(fixedValue) + ', ' + STR(offset))
END SUB
```

**Explication des paramètres et du déroulement:**

- Random(10) donne 0..9, jamais 10. Random(7,7) donne toujours 7. Random(-2,2) peut donner -2,-1,0,1,2. Chaque expression effectue un tirage distinct.

---

[ru](API-UO-Random) · [en](API-UO-Random-en) · [uk](API-UO-Random-uk) · [de](API-UO-Random-de) · [fr](API-UO-Random-fr) · [it](API-UO-Random-it) · [es](API-UO-Random-es) · [zh-tw](API-UO-Random-zh-tw) · [ja](API-UO-Random-ja) · [ko](API-UO-Random-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
