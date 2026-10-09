# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le dernier horodatage de provisionnement de la cible via WaitTargetObject/WaitTargetTile et leurs shells appelants.

## Syntaxe exacte

```text
UO.TicksTarget() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à compter du lancement de runtime. Avant la première préparation de ce type - 0. Il s'agit d'une marque, pas d'une durée d'attente, pas d'une milliseconde, ni d'un objectif ID.

## Comportement

- Immédiat TargetToObject/TargetToTile/TargetToXYZ ne prépare pas la file d'attente et ne met pas à jour cette marque.
- Certaines commandes de recherche mettent la réponse directement via bridge ; TicksTarget n'est pas l'heure universelle de tout changement target.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TicksTarget

Lit le dernier horodatage de provisionnement de la cible via WaitTargetObject/WaitTargetTile et leurs shells appelants.

Formulaires enregistrés :
```text
UO.TicksTarget() -> Integer
```

Immédiat TargetToObject/TargetToTile/TargetToXYZ ne prépare pas la file d'attente et ne met pas à jour cette marque.

Fragment testé C# :
```csharp
public int TicksTarget() => ticksTarget;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TicksTarget`.

Integer — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à compter du lancement de runtime. Avant la première préparation de ce type - 0. Il s'agit d'une marque, pas d'une durée d'attente, pas d'une milliseconde, ni d'un objectif ID.


## Exemples

### Rappelez-vous le moment de la préparation

```vb
# Rappelez-vous le moment de la préparation
#
# Lit l'horodatage de la dernière préparation de la cible via WaitTargetObject/WaitTargetTile et leur
# appeler des obus.
#
# Integer — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à compter du lancement de runtime.
# Avant la première préparation de ce type - 0. Ceci est une marque, pas un délai d'attente, pas des millisecondes, et pas ID
# objectifs.

SUB Main()
    # Il n’y a pas d’arguments ; WaitTargetSelf met à jour l'élévation.
    # stamp se mesure en dixièmes de seconde.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; WaitTargetSelf met à jour l'élévation.
- stamp se mesure en dixièmes de seconde.

### Calculer le temps écoulé

```vb
# Calculer le temps écoulé
#
# Lit l'horodatage de la dernière préparation de la cible via WaitTargetObject/WaitTargetTile et leur
# appeler des obus.
#
# Integer — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à compter du lancement de runtime.
# Avant la première préparation de ce type - 0. Ceci est une marque, pas un délai d'attente, pas des millisecondes, et pas ID
# objectifs.

SUB Main()
    # WAIT=250 millisecondes.
    # En raison du caractère discret de la marque elapsed, il s'agit généralement de 2 ou 3, et non de 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT=250 millisecondes.
- En raison du caractère discret de la marque elapsed, il s'agit généralement de 2 ou 3, et non de 250.

### Assurer la même heure pour le numérique serial

```vb
# Assurer la même heure pour le numérique serial
#
# Lit l'horodatage de la dernière préparation de la cible via WaitTargetObject/WaitTargetTile et leur
# appeler des obus.
#
# Integer — la valeur de UO.Timer au moment de la préparation, en dixièmes de seconde à compter du lancement de runtime.
# Avant la première préparation de ce type - 0. Ceci est une marque, pas un délai d'attente, pas des millisecondes, et pas ID
# objectifs.

SUB Main()
    # selfId - Integer serial de votre personnage.
    # La forme numérique met à jour la marque comme la forme chaîne ; TicksTarget n’a aucun paramètre.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Explication des paramètres et du déroulement:**

- selfId - Integer serial de votre personnage.
- La forme numérique met à jour la marque comme la forme chaîne ; TicksTarget n’a aucun paramètre.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
