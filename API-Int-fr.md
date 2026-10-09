# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Int(value) arrondit un nombre Basic vers moins l’infini.

## Syntaxe exacte

```text
Int(value:Any) -> Integer
```

## Paramètres

- `value` — Un Integer/Decimal ou texte numérique obligatoire. Le séparateur est le point quelle que soit la langue. Texte invalide, Array, Object et Unit deviennent 0; contrôlez les saisies avec IsNumeric.

## Retour

Integer: floor(value), par exemple 2.9 -> 2 et -2.9 -> -3. Le résultat doit tenir dans Int32 signé; évitez valeurs non finies et dépassements. Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

## Comportement

- Calcul local sans requête au jeu. Omettre l’argument est une erreur. Les attributs utilisent UO.Int()/UO.Str(), pas Int()/Str(). Int appelle BasicDouble puis Math.Floor; Str choisit InternalSubrutines.Str selon le type et formate sans dépendre de la langue.
- Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Register

Int(value) arrondit le nombre Basic à moins l'infini. Les deux fonctions sont évaluées localement sans référence au jeu. L'absence d'argument est une erreur. Int() et Str() ne lisent pas les caractéristiques : UO.Int() et UO.Str() sont utilisées pour cela. Int passe par BasicDouble et Math.Floor ; Str sélectionne le InternalSubrutines.Str correspondant avec un formatage indépendant de la langue. Après arrondi, le résultat doit être définitif et se situer dans -2147483648..2147483647. NaN, l'infini et le dépassement de cette plage provoquent une erreur d'exécution disponible dans TRY/CATCH ; FINALLY est en cours d'exécution. Si une erreur se produit, l'affectation ne modifie pas la valeur précédente de la variable. Le numéro n'est pas coupé ni remplacé par le minimum Integer. Cette règle est commune aux CInt, CLng, Int et Fix ; le texte incorrect est converti en 0 selon la même règle.

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : Integer : floor(value), par exemple 2.9 -> 2, -2.9 -> -3. Le nombre arrondi doit correspondre au Int32 signé ; n'utilisez pas l'infini, NaN et le dépassement de plage. Après arrondi, le résultat doit être définitif et se situer dans -2147483648..2147483647. NaN, l'infini et le dépassement de cette plage provoquent une erreur d'exécution disponible dans TRY/CATCH ; FINALLY est en cours d'exécution. Si une erreur se produit, l'affectation ne modifie pas la valeur précédente de la variable. Le numéro n'est pas coupé ni remplacé par le minimum Integer. Cette règle est commune aux CInt, CLng, Int et Fix ; le texte incorrect est converti en 0 selon la même règle.


## Exemples

### Int — 1

```vb
# Int — 1
#
# Int(value) arrondit un nombre Basic vers moins l’infini.
#
# Integer: floor(value), par exemple 2.9 -> 2 et -2.9 -> -3. Le résultat doit tenir dans Int32
# signé; évitez valeurs non finies et dépassements. Après arrondi, le résultat doit être fini et
# compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent
# une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve
# la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette
# règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

SUB Main()
    # value=2.9. L’arrondi inférieur donne Integer 2, renvoyé par Main.

    RETURN Int(2.9)
END SUB
```

**Explication des paramètres et du déroulement:**

- value=2.9. L’arrondi inférieur donne Integer 2, renvoyé par Main.

### Int — 2

```vb
# Int — 2
#
# Int(value) arrondit un nombre Basic vers moins l’infini.
#
# Integer: floor(value), par exemple 2.9 -> 2 et -2.9 -> -3. Le résultat doit tenir dans Int32
# signé; évitez valeurs non finies et dépassements. Après arrondi, le résultat doit être fini et
# compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent
# une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve
# la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette
# règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

SUB Main()
    # value=-2.9. L’arrondi inférieur donne -3, contrairement à la troncature vers zéro qui
    # donnerait -2. Main renvoie Integer -3.

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**Explication des paramètres et du déroulement:**

- value=-2.9. L’arrondi inférieur donne -3, contrairement à la troncature vers zéro qui donnerait -2. Main renvoie Integer -3.

### Int — 3

```vb
# Int — 3
#
# Int(value) arrondit un nombre Basic vers moins l’infini.
#
# Integer: floor(value), par exemple 2.9 -> 2 et -2.9 -> -3. Le résultat doit tenir dans Int32
# signé; évitez valeurs non finies et dépassements. Après arrondi, le résultat doit être fini et
# compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent
# une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve
# la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette
# règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

SUB Main()
    # WholeUnits reçoit total=27 et size=5. Si size<=0, résultat 0; sinon Int(total/size) arrondit
    # 5.4 vers le bas. Main renvoie 5 unités complètes. La fonction et ses deux paramètres sont
    # entièrement définis.

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**Explication des paramètres et du déroulement:**

- WholeUnits reçoit total=27 et size=5. Si size<=0, résultat 0; sinon Int(total/size) arrondit 5.4 vers le bas. Main renvoie 5 unités complètes. La fonction et ses deux paramètres sont entièrement définis.

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
