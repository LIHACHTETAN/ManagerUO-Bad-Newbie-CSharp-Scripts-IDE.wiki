# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: fr -->

Break termine la boucle englobante la plus proche dans la procédure courante, par exemple après avoir trouvé un objet. Cette boucle ne recommence pas.

## Syntaxe exacte

```text
Break
```

## Paramètres


## Retour

Aucune valeur retournée. Ce n’est pas une fonction ; ne pas affecter son résultat ni comparer à True/False. Main calcule 8, 3 et 11 dans les exemples.

## Comportement

- Écrire Break seul, sans argument, parenthèses ni UO. Boucles : For, For Each, While, Do/Loop et Repeat/Until. IF et Select Case ne sont pas des cibles ; la boucle englobante reste la cible.
- L’exécution reprend après la boucle, les boucles externes continuent. Finally et la libération des ressources Using quittées sont exécutés ; une erreur de nettoyage peut interrompre le transfert. Les actions précédentes ne sont pas annulées et les autres scripts ne sont pas arrêtés.
- Hors boucle, Break reste sans effet avec avertissement SC010. Une boucle dans l’appelant ne compte pas. Quitter une procédure avec Return, Exit Sub ou Exit Function, un Select avec Exit Select.

## Exemples

### 1. Premier résultat

```vb
# items contient 3, 8, 12, seuil 5. À 8, found=8 puis sortie de For Each. 12 n’est pas examiné ; sans résultat, -1 reste inchangé.
Option Explicit On
Sub Main()
    Var items = List()
    items.Add(3)
    items.Add(8)
    items.Add(12)
    Var found = -1
    For Each item In items
        If item >= 5 Then
            found = item
            Break
        End If
    Next
    Return found
End Sub
```

**Explication des paramètres et du déroulement:**

items contient 3, 8, 12, seuil 5. À 8, found=8 puis sortie de For Each. 12 n’est pas examiné ; sans résultat, -1 reste inchangé.

### 2. Boucle interne seulement

```vb
# Dans chacun des trois groupes, candidate=1 sélectionne Case 1. Break quitte le For interne et ignore count+=100 ; le For externe continue. Résultat 3.
Option Explicit On
Sub Main()
    Var count = 0
    For Var group = 1 To 3
        For Var candidate = 1 To 4
            Select Case candidate
            Case 1
                count += 1
                Break
            End Select
            count += 100
        Next
    Next
    Return count
End Sub
```

**Explication des paramètres et du déroulement:**

Dans chacun des trois groupes, candidate=1 sélectionne Case 1. Break quitte le For interne et ignore count+=100 ; le For externe continue. Résultat 3.

### 3. Exécuter Finally

```vb
# La première tentative donne attempts=1. Break ignore +100 mais Finally donne cleanup=1. Après Do, Main retourne 11.
Option Explicit On
Sub Main()
    Var attempts = 0
    Var cleanup = 0
    Do While attempts < 3
        Try
            attempts += 1
            Break
            attempts += 100
        Finally
            cleanup += 1
        End Try
    Loop
    Return attempts * 10 + cleanup
End Sub
```

**Explication des paramètres et du déroulement:**

La première tentative donne attempts=1. Break ignore +100 mais Finally donne cleanup=1. Après Do, Main retourne 11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
