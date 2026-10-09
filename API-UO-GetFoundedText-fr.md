# UO.GetFoundedText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le texte mémorisé de l’entrée du journal sélectionnée par ce script.

## Syntaxe exacte

```text
UO.GetFoundedText() -> String
```

## Paramètres

Aucun paramètre.

## Retour

String — texte sélectionné, ou chaîne vide si aucune entrée n’est sélectionnée. Une entrée existante peut aussi avoir un texte vide. Ce n’est ni un serial, ni un index, ni un indicateur booléen de réussite.

## Comportement

- InJournal, InJournalBetweenTimes, Journal/GetJournal et LastJournalMessage remplacent la sélection. Une recherche infructueuse, un index Journal invalide ou un effacement par ce script la réinitialise. Aucun argument ; aucune nouvelle recherche.
- Les nouveaux messages ne remplacent pas le texte mémorisé. Si l’entrée est supprimée ou évincée, le texte reste disponible, mais GetFoundedTextIndex/LineIndex vaut -1. Un autre script peut vider le journal partagé ; les variables mémorisées restent inchangées.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetFoundedText

Renvoie le texte de l'entrée de journal sélectionnée. Recherchez et Journal/GetJournal/LastJournalMessage enregistrez le texte et les champs d'un enregistrement dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est supprimé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection. Getter n'exécute pas de recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche. Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetFoundedText`.

Résultat de la commande externe : String - texte de l'entrée sélectionnée ; ligne vide sans sélection. Un texte vide est acceptable pour une entrée existante.


## Exemples

### Lire un message trouvé

```vb
# Lire un message trouvé
#
# Lit le texte mémorisé de l’entrée du journal sélectionnée par ce script.
#
# String — texte sélectionné, ou chaîne vide si aucune entrée n’est sélectionnée. Une entrée
# existante peut aussi avoir un texte vide. Ce n’est ni un serial, ni un index, ni un indicateur
# booléen de réussite.

SUB Main()
    # needle est une sous-chaîne sensible à la casse. Vérifiez InJournal > 0 : le résultat est la
    # position plus 1, pas le nombre de correspondances.

    IF UO.InJournal('needle') > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- needle est une sous-chaîne sensible à la casse. Vérifiez InJournal > 0 : le résultat est la position plus 1, pas le nombre de correspondances.

### Lire une ligne sélectionnée

```vb
# Lire une ligne sélectionnée
#
# Lit le texte mémorisé de l’entrée du journal sélectionnée par ce script.
#
# String — texte sélectionné, ou chaîne vide si aucune entrée n’est sélectionnée. Une entrée
# existante peut aussi avoir un texte vide. Ce n’est ni un serial, ni un index, ni un indicateur
# booléen de réussite.

SUB Main()
    # Journal(0) sélectionne l’entrée la plus récente. Conservez texte et index avant Print, qui
    # peut ajouter un message. Un texte vide ne prouve pas l’absence de l’entrée.

    VAR latest = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR text = UO.GetFoundedText()
    IF index >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Journal(0) sélectionne l’entrée la plus récente. Conservez texte et index avant Print, qui peut ajouter un message. Un texte vide ne prouve pas l’absence de l’entrée.

### Conserver le texte avant une autre recherche

```vb
# Conserver le texte avant une autre recherche
#
# Lit le texte mémorisé de l’entrée du journal sélectionnée par ce script.
#
# String — texte sélectionné, ou chaîne vide si aucune entrée n’est sélectionnée. Une entrée
# existante peut aussi avoir un texte vide. Ce n’est ni un serial, ni un index, ni un indicateur
# booléen de réussite.

SUB Main()
    # saved copie le premier résultat avant que la seconde recherche ne remplace la sélection. Les
    # recherches et messages suivants ne modifient pas cette variable.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedText()
        VAR another = UO.InJournal('failed')
        UO.Print(saved)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- saved copie le premier résultat avant que la seconde recherche ne remplace la sélection. Les recherches et messages suivants ne modifient pas cette variable.

---

[ru](API-UO-GetFoundedText) · [en](API-UO-GetFoundedText-en) · [uk](API-UO-GetFoundedText-uk) · [de](API-UO-GetFoundedText-de) · [fr](API-UO-GetFoundedText-fr) · [it](API-UO-GetFoundedText-it) · [es](API-UO-GetFoundedText-es) · [zh-tw](API-UO-GetFoundedText-zh-tw) · [ja](API-UO-GetFoundedText-ja) · [ko](API-UO-GetFoundedText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
