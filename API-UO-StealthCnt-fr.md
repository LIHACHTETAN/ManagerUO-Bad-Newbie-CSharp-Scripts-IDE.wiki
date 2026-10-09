# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le compteur de décalage de furtivité local du personnage.

## Syntaxe exacte

```text
UO.StealthCnt() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer — montant accumulé de max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Il ne s'agit pas d'un nombre garanti d'étapes du serveur stealth ni d'une limite restante.

## Comportement

- Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, par rapport aux précédents X/Y enregistrés, ajoute le décalage et met à jour les coordonnées.
- Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n'augmente pas le compteur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. StealthCnt

Lit le compteur de décalage de furtivité local du personnage.

Integer — montant accumulé de max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Il ne s'agit pas d'un nombre garanti d'étapes du serveur stealth ni d'une limite restante.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `StealthCnt`.

Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n'augmente pas le compteur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit le compteur de décalage de furtivité local du personnage.
#
# Integer — montant accumulé de max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Ce n'est pas
# nombre garanti d'étapes du serveur stealth et aucune limite restante.

Sub Main()
    # Lit le compteur de décalage de furtivité local du personnage.

    # Lit le compteur de décalage de furtivité local du personnage.
    UO.Print(UO.StealthCnt())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit le compteur de décalage de furtivité local du personnage.

### Option explicite

```vb
# Option explicite
#
# Lit le compteur de décalage de furtivité local du personnage.
#
# Integer — montant accumulé de max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Ce n'est pas
# nombre garanti d'étapes du serveur stealth et aucune limite restante.

Sub Main()
    # Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1).
    # En mode furtif, compare avec les X/Y enregistrés précédemment, ajoute le décalage et les mises à jour
    # coordonnées.

    # Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, par rapport aux précédents X/Y enregistrés, ajoute le décalage et met à jour les coordonnées.
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**Explication des paramètres et du déroulement:**

- Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, par rapport aux précédents X/Y enregistrés, ajoute le décalage et met à jour les coordonnées.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit le compteur de décalage de furtivité local du personnage.
#
# Integer — montant accumulé de max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Ce n'est pas
# nombre garanti d'étapes du serveur stealth et aucune limite restante.

Sub Main()
    # Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ;
    # changer Z sans X/Y n'augmente pas le compteur.

    # Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n'augmente pas le compteur.
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n'augmente pas le compteur.

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
