# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Le nombre requis d’apparitions de server menu est limité.

## Syntaxe exacte

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Paramètres

- `delay` — Integer timeout en millisecondes, le négatif devient 0. Même avec 0, une seule vérification est effectuée.
- `delayValue` — Integer timeout en millisecondes, le négatif devient 0. Même avec 0, une seule vérification est effectuée.
- `menuCount` — Nombre d'apparitions facultatif, minimum 1 ; par défaut 1. Ce n'est pas le nombre d'éléments de menu.
- `menuCountValue` — Nombre d'apparitions facultatif, minimum 1 ; par défaut 1. Ce n'est pas le nombre d'éléments de menu.
- `blockMenu` — Un nombre facultatif différent de zéro ferme menu lorsque la condition est remplie ; 0 le quitte.
- `blockMenuValue` — Un nombre facultatif différent de zéro ferme menu lorsque la condition est remplie ; 0 le quitte.
- `menuName` — Titre exact facultatif, sensible à la casse ; vide permet à n'importe qui.
- `menuNameValue` — Titre exact facultatif, sensible à la casse ; vide permet à n'importe qui.
- `skillOrSerial` — Dernier argument facultatif : TriggerWaitAction peut d'abord utiliser la compétence nommée ou l'objet nommé serial. Par défaut, 0 n'est aucune action.

## Retour

Integer Boolean : 1 - au moins menuCount différentes apparitions ont été remarquées et la dernière a le titre souhaité ; 0 - timeout. Le menu existant peut être compté immédiatement.

## Comportement

- Après TriggerWaitAction se lit GetLastMenuIdentity ; le nouveau identity augmente le compteur. Un identity vide réinitialise la mémoire du précédent, afin que le même menu puisse être recompté après la fermeture/réouverture.
- La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitingForMenu

Le nombre requis d’apparitions de server menu est limité.

Après TriggerWaitAction se lit GetLastMenuIdentity ; le nouveau identity augmente le compteur. Un identity vide réinitialise la mémoire du précédent, afin que le même menu puisse être recompté après la fermeture/réouverture.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitingForMenu`.

#### 2. TriggerWaitAction

Après TriggerWaitAction se lit GetLastMenuIdentity ; le nouveau identity augmente le compteur. Un identity vide réinitialise la mémoire du précédent, afin que le même menu puisse être recompté après la fermeture/réouverture.

La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

Integer Boolean : 1 - au moins menuCount différentes apparitions ont été remarquées et la dernière a le titre souhaité ; 0 - timeout. Le menu existant peut être compté immédiatement.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLastMenuCaption`.

La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Le nombre requis d’apparitions de server menu est limité.
#
# Integer Boolean : 1 - un minimum de menuCount différentes apparences ont été remarquées et la dernière a celle souhaitée
# titre ; 0 - timeout. Le menu existant peut être compté immédiatement.

Sub Main()
    # Le nombre requis d’apparitions de server menu est limité.

    # Le nombre requis d’apparitions de server menu est limité.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Explication des paramètres et du déroulement:**

- Le nombre requis d’apparitions de server menu est limité.

### Option explicite

```vb
# Option explicite
#
# Le nombre requis d’apparitions de server menu est limité.
#
# Integer Boolean : 1 - un minimum de menuCount différentes apparences ont été remarquées et la dernière a celle souhaitée
# titre ; 0 - timeout. Le menu existant peut être compté immédiatement.

Sub Main()
    # Après TriggerWaitAction se lit GetLastMenuIdentity ; le nouveau identity augmente le compteur. Vide
    # identity réinitialise la mémoire du précédent, de sorte que le même menu après fermeture/réouverture peut
    # compter à nouveau.

    # Après TriggerWaitAction se lit GetLastMenuIdentity ; le nouveau identity augmente le compteur. Un identity vide réinitialise la mémoire du précédent, afin que le même menu puisse être recompté après la fermeture/réouverture.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Après TriggerWaitAction se lit GetLastMenuIdentity ; le nouveau identity augmente le compteur. Un identity vide réinitialise la mémoire du précédent, afin que le même menu puisse être recompté après la fermeture/réouverture.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Le nombre requis d’apparitions de server menu est limité.
#
# Integer Boolean : 1 - un minimum de menuCount différentes apparences ont été remarquées et la dernière a celle souhaitée
# titre ; 0 - timeout. Le menu existant peut être compté immédiatement.

Sub Main()
    # La limite count est vérifiée uniquement avec un nouveau identity. Si cela correspond, blockMenu se ferme
    # menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

    # La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La limite count est vérifiée uniquement avec un nouveau identity. Si et correspond, blockMenu ferme menu. Entre les chèques Wait à 25 ms ; l'en-tête est vérifié par Ordinal, et non par substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
