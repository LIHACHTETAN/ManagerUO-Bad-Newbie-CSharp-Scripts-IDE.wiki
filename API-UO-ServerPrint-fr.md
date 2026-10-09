# UO.ServerPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche un message local de progression ou une condition d’arrêt. Vous le voyez, pas les autres joueurs.

## Syntaxe exacte

```text
UO.ServerPrint(message:String) -> Unit
```

## Paramètres

- `message` — Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

## Retour

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

## Comportement

- La ligne apparaît en bas à gauche du jeu et dans le journal local, avec une copie dans la sortie IDE. Dans le journal commun du gestionnaire, activez les messages de script (script), disponibles même sans fenêtre de jeu. Le filtre des messages système du serveur (system) ne les sélectionne pas. Aucun paquet de parole n’est envoyé. Pour du texte au-dessus de la tête, utilisez UO.CharPrint.
- Afficher un message ajoute lui-même une entrée au journal. Enregistrez le résultat de recherche ou la dernière ligne avant le diagnostic. Dans une boucle rapide, signalez les changements plutôt que chaque passage.
- Sans couleur, le hue est 0x03B2. UO.Print(text, color) reçoit le texte en premier ; UO.ColorPrint(color, text) reçoit la couleur en premier.
- Malgré Server dans le nom ou la ressemblance avec un message reçu, seul du texte local est affiché. Utilisez UO.Say pour parler dans le monde.
- [UO.Print](API-UO-Print-fr) · [UO.CharPrint](API-UO-CharPrint-fr) · [UO.Say](API-UO-Say-fr) · [UO.ConColor](API-UO-ConColor-fr)

### Fonctions internes : de l’appel au résultat

La ligne apparaît en bas à gauche du jeu et dans le journal local, avec une copie dans la sortie IDE. Dans le journal commun du gestionnaire, activez les messages de script (script), disponibles même sans fenêtre de jeu. Le filtre des messages système du serveur (system) ne les sélectionne pas. Aucun paquet de parole n’est envoyé. Pour du texte au-dessus de la tête, utilisez UO.CharPrint.

#### 1. ServerPrint

Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

Sans couleur, le hue est 0x03B2. UO.Print(text, color) reçoit le texte en premier ; UO.ColorPrint(color, text) reçoit la couleur en premier.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ServerPrint`.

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
    UO.ServerPrint("Processed item entries: " + CStr(processed))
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
        UO.ServerPrint("Too heavy: " + CStr(weight) + "/" + CStr(maximum))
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
        UO.ServerPrint("Weight changed: " + CStr(current))
    END IF
    RETURN current
END SUB
```

**Explication des paramètres et du déroulement:**

- Main mémorise le poids, attend 1000 millisecondes puis appelle ReportWeight, entièrement défini. Cet auxiliaire affiche seulement les changements et renvoie le nouveau poids. Il ne crée pas de boucle infinie.

---

[ru](API-UO-ServerPrint) · [en](API-UO-ServerPrint-en) · [uk](API-UO-ServerPrint-uk) · [de](API-UO-ServerPrint-de) · [fr](API-UO-ServerPrint-fr) · [it](API-UO-ServerPrint-it) · [es](API-UO-ServerPrint-es) · [zh-tw](API-UO-ServerPrint-zh-tw) · [ja](API-UO-ServerPrint-ja) · [ko](API-UO-ServerPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
