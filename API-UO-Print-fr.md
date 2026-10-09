# UO.Print

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche un message local de progression ou une condition d’arrêt. Vous le voyez, pas les autres joueurs.

## Syntaxe exacte

```text
UO.Print(msg:Any) -> Unit
UO.Print(msg:Any, color:Any) -> Unit
```

## Paramètres

- `msg` — Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.
- `color` — Hue UO, pas RGB. Nombre ou chaîne hexadécimale ; seuls les 16 bits de poids faible sont utilisés. Ce n’est pas un graphic/type. Les exemples choisissent 0x0044. Sans couleur, le hue est 0x03B2. UO.Print(text, color) reçoit le texte en premier ; UO.ColorPrint(color, text) reçoit la couleur en premier.

## Retour

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

## Comportement

- La ligne apparaît en bas à gauche du jeu et dans le journal local, avec une copie dans la sortie IDE. Dans le journal commun du gestionnaire, activez les messages de script (script), disponibles même sans fenêtre de jeu. Le filtre des messages système du serveur (system) ne les sélectionne pas. Aucun paquet de parole n’est envoyé. Pour du texte au-dessus de la tête, utilisez UO.CharPrint.
- Afficher un message ajoute lui-même une entrée au journal. Enregistrez le résultat de recherche ou la dernière ligne avant le diagnostic. Dans une boucle rapide, signalez les changements plutôt que chaque passage.
- Sans couleur, le hue est 0x03B2. UO.Print(text, color) reçoit le texte en premier ; UO.ColorPrint(color, text) reçoit la couleur en premier.
- [UO.Print](API-UO-Print-fr) · [UO.CharPrint](API-UO-CharPrint-fr) · [UO.Say](API-UO-Say-fr) · [UO.ConColor](API-UO-ConColor-fr)

### Fonctions internes : de l’appel au résultat

La ligne apparaît en bas à gauche du jeu et dans le journal local, avec une copie dans la sortie IDE. Dans le journal commun du gestionnaire, activez les messages de script (script), disponibles même sans fenêtre de jeu. Le filtre des messages système du serveur (system) ne les sélectionne pas. Aucun paquet de parole n’est envoyé. Pour du texte au-dessus de la tête, utilisez UO.CharPrint.

#### 1. Print

Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

Sans couleur, le hue est 0x03B2. UO.Print(text, color) reçoit le texte en premier ; UO.ColorPrint(color, text) reçoit la couleur en premier.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Print`.

#### 2. PrintClientMessage

Affiche un message local de progression ou une condition d’arrêt. Vous le voyez, pas les autres joueurs.

La ligne apparaît en bas à gauche du jeu et dans le journal local, avec une copie dans la sortie IDE. Dans le journal commun du gestionnaire, activez les messages de script (script), disponibles même sans fenêtre de jeu. Le filtre des messages système du serveur (system) ne les sélectionne pas. Aucun paquet de parole n’est envoyé. Pour du texte au-dessus de la tête, utilisez UO.CharPrint.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `PrintClientMessage`.

#### 3. Print

Afficher un message ajoute lui-même une entrée au journal. Enregistrez le résultat de recherche ou la dernière ligne avant le diagnostic. Dans une boucle rapide, signalez les changements plutôt que chaque passage.

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `Print`.




## Exemples

### Compte rendu

```vb
# Compte rendu
#
# Affiche un message local de progression ou une condition d’arrêt. Vous le voyez, pas les
# autres joueurs.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # processed=12 est un exemple de nombre d’objets déjà traités. CStr le convertit en texte.
    # L’exemple ne fait qu’afficher ce nombre, sans déplacer d’objets.

    VAR processed = 12
    UO.Print("Processed item entries: " + CStr(processed), 0x0044)
END SUB
```

**Explication des paramètres et du déroulement:**

- processed=12 est un exemple de nombre d’objets déjà traités. CStr le convertit en texte. L’exemple ne fait qu’afficher ce nombre, sans déplacer d’objets.

### Avertissement de surcharge

```vb
# Avertissement de surcharge
#
# Affiche un message local de progression ou une condition d’arrêt. Vous le voyez, pas les
# autres joueurs.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # Lit le poids et sa limite. Une limite inconnue ou nulle ne constitue pas une surcharge. Si
    # weight >= maximum, affiche une ligne puis quitte Main ; aucun objet n’est jeté.

    VAR weight = UO.Weight()
    VAR maximum = UO.MaxWeight()
    IF maximum > 0 AND weight >= maximum THEN
        UO.Print("Too heavy: " + CStr(weight) + "/" + CStr(maximum), 0x0044)
        RETURN
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Lit le poids et sa limite. Une limite inconnue ou nulle ne constitue pas une surcharge. Si weight >= maximum, affiche une ligne puis quitte Main ; aucun objet n’est jeté.

### Signaler seulement un changement de poids

```vb
# Signaler seulement un changement de poids
#
# Affiche un message local de progression ou une condition d’arrêt. Vous le voyez, pas les
# autres joueurs.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # Main mémorise le poids, attend 1000 millisecondes puis appelle ReportWeight, entièrement
    # défini. Cet auxiliaire affiche seulement les changements et renvoie le nouveau poids. Il ne
    # crée pas de boucle infinie.

    VAR previous = UO.Weight()
    UO.Wait(1000)
    previous = ReportWeight(previous, UO.Weight())
END SUB

SUB ReportWeight(previous, current)
    IF previous <> current THEN
        UO.Print("Weight changed: " + CStr(current), 0x0044)
    END IF
    RETURN current
END SUB
```

**Explication des paramètres et du déroulement:**

- Main mémorise le poids, attend 1000 millisecondes puis appelle ReportWeight, entièrement défini. Cet auxiliaire affiche seulement les changements et renvoie le nouveau poids. Il ne crée pas de boucle infinie.

---

[ru](API-UO-Print) · [en](API-UO-Print-en) · [uk](API-UO-Print-uk) · [de](API-UO-Print-de) · [fr](API-UO-Print-fr) · [it](API-UO-Print-it) · [es](API-UO-Print-es) · [zh-tw](API-UO-Print-zh-tw) · [ja](API-UO-Print-ja) · [ko](API-UO-Print-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
