# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime le mot Alarm dans le journal système local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.

## Syntaxe exacte

```text
UO.Alarm() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Exécuter sur une ligne distincte. Il ne s'agit pas de Boolean ni d'une confirmation que l'utilisateur a vu le message.

## Comportement

- Seule la forme UO.Alarm() sans paramètres est enregistrée. Pour votre propre texte, utilisez UO.Print(text).
- La commande ne joue pas de son, ne fait pas clignoter une icône et n'active pas de fenêtre. Le message reste local : il n'est pas envoyé sur le chat du jeu.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Sélectionne alarm et appelle SystemMessage("Alarm").

SystemMessage envoie une chaîne au client bridge et renvoie Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Vérifiez la syntaxe d'enregistrement disponible : le gestionnaire interne est capable de lire l'argument, mais le formulaire Alarm(text) n'est pas enregistré et ne peut pas être appelé.


## Exemples

### Notez-le dans le journal

```vb
# Notez-le dans le journal
#
# Imprime le mot Alarm dans le journal système local ClassicUO. À utiliser comme note sur
# l'occurrence d'une condition dans le script.
#
# Unit - aucune valeur. Exécuter sur une ligne distincte. Il ne s'agit pas de Boolean ni d'une
# confirmation que l'utilisateur a vu le message.

SUB Main()
    # Il n'y a aucun paramètre ; Le mot Alarm apparaît dans le journal système.

    # Il n'y a aucun paramètre ; Le mot Alarm apparaît dans le journal système.
    UO.Alarm()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a aucun paramètre ; Le mot Alarm apparaît dans le journal système.

### Avertir lorsque la santé est faible

```vb
# Avertir lorsque la santé est faible
#
# Imprime le mot Alarm dans le journal système local ClassicUO. À utiliser comme note sur
# l'occurrence d'une condition dans le script.
#
# Unit - aucune valeur. Exécuter sur une ligne distincte. Il ne s'agit pas de Boolean ni d'une
# confirmation que l'utilisateur a vu le message.

SUB Main()
    # Alarm n'a pas de paramètre de texte. Life renvoie le nombre HP ; Print ajoute une description
    # claire de la raison.

    # Nous comparons la santé actuelle du personnage avec le seuil 30 HP.
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Alarm n'a pas de paramètre de texte. Life renvoie le nombre HP ; Print ajoute une description claire de la raison.

### Marquer le résultat de la recherche

```vb
# Marquer le résultat de la recherche
#
# Imprime le mot Alarm dans le journal système local ClassicUO. À utiliser comme note sur
# l'occurrence d'une condition dans le script.
#
# Unit - aucune valeur. Exécuter sur une ligne distincte. Il ne s'agit pas de Boolean ni d'une
# confirmation que l'utilisateur a vu le message.

SUB Main()
    # 0x0EED - type or, -1 - n'importe quelle couleur, backpack - sac à dos. Alarm est appelé
    # uniquement lorsque serial est trouvé ; Ne mettez pas un tel appel en boucle sans tarder.

    # 0x0EED - type or, -1 - n'importe quelle couleur, backpack - sac à dos. Alarm est appelé uniquement lorsque serial est trouvé ; Ne mettez pas un tel appel en boucle sans tarder.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0EED - type or, -1 - n'importe quelle couleur, backpack - sac à dos. Alarm est appelé uniquement lorsque serial est trouvé ; Ne mettez pas un tel appel en boucle sans tarder.

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
