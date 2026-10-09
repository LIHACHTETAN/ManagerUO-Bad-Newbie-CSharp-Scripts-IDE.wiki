# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit ou marque un décès constaté pour la première fois.

## Syntaxe exacte

```text
UO.TicksDead() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer - UO.Timer en dixièmes de seconde depuis le début de runtime, à l'origine 0. Pas le nombre de décès ni la durée du décès.

## Comportement

- A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.
- Il s'agit de l'horodatage du premier appel TicksDead au moment du décès observé, et non de l'heure exacte de l'événement serveur. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TicksDead

Lit ou marque un décès constaté pour la première fois.

A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TicksDead`.

#### 2. Timer

A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.

Integer - UO.Timer en dixièmes de seconde depuis le début de runtime, à l'origine 0. Pas le nombre de décès ni la durée du décès.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Timer`.

Il s'agit de l'horodatage du premier appel TicksDead au moment du décès observé, et non de l'heure exacte de l'événement serveur. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit ou marque un décès constaté pour la première fois.
#
# Integer - UO.Timer en dixièmes de seconde depuis le début de runtime, à l'origine 0. Pas le nombre de morts et pas
# durée du décès.

Sub Main()
    # Lit ou marque un décès constaté pour la première fois.

    # Lit ou marque un décès constaté pour la première fois.
    UO.Print(UO.TicksDead())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit ou marque un décès constaté pour la première fois.

### Option explicite

```vb
# Option explicite
#
# Lit ou marque un décès constaté pour la première fois.
#
# Integer - UO.Timer en dixièmes de seconde depuis le début de runtime, à l'origine 0. Pas le nombre de morts et pas
# durée du décès.

Sub Main()
    # A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon revient
    # ancien ticksDead. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.

    # A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit ou marque un décès constaté pour la première fois.
#
# Integer - UO.Timer en dixièmes de seconde depuis le début de runtime, à l'origine 0. Pas le nombre de morts et pas
# durée du décès.

Sub Main()
    # Il s'agit de la marque du premier appel de TicksDead au moment du décès constaté, et non de l'heure exacte du serveur
    # événements. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.

    # Il s'agit de l'horodatage du premier appel TicksDead au moment du décès observé, et non de l'heure exacte de l'événement serveur. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit de l'horodatage du premier appel TicksDead au moment du décès observé, et non de l'heure exacte de l'événement serveur. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
