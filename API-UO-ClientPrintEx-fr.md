# UO.ClientPrintEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche un texte visible seulement par vous au-dessus d’un objet chargé, par exemple une cible sélectionnée ou un avertissement sur votre personnage. Ce n’est ni une parole ni un message en bas de l’écran.

## Syntaxe exacte

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```

## Paramètres

- `SenderID` — Serial de l’objet, pas son graphic/type ni une coordonnée. UO.CharPrint à trois arguments résout aussi self, lasttarget et les noms d’objets enregistrés. SenderID de UO.ClientPrintEx exige un nombre tel que UO.Hex2Int(UO.GetSerial("self")), sans résolution des alias textuels.
- `Color` — Hue UO, pas RGB. Utilise les 16 bits de poids faible, par exemple 0x0044. -1 devient 0xFFFF, pas « toute couleur ». ConColor n’intervient pas.
- `Font` — Indice de police UO, pas une taille en points ni une police Windows. Limité à 0..255 ; la disponibilité dépend des fichiers du jeu. Les exemples utilisent 3.
- `Text` — Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

## Retour

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

## Comportement

- L’objet doit exister dans le monde chargé et ne pas être détruit. Un texte vide ou une cible absente n’est pas dessiné. La commande ne charge aucun objet depuis le serveur. Le serveur et les autres joueurs ne reçoivent rien. Sans fenêtre graphique, cette étiquette n’est pas visible ; utilisez le journal système du gestionnaire pour les diagnostics.
- UO.CharPrint(color, msg) choisit votre personnage, UO.CharPrint(id, color, msg) l’objet indiqué. Les deux utilisent la police 3. UO.ClientPrintEx exige les quatre arguments : SenderID, Color, Font, Text.
- Indice de police UO, pas une taille en points ni une police Windows. Limité à 0..255 ; la disponibilité dépend des fichiers du jeu. Les exemples utilisent 3.
- GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.
- [UO.Print](API-UO-Print-fr) · [UO.CharPrint](API-UO-CharPrint-fr) · [UO.ClientPrintEx](API-UO-ClientPrintEx-fr) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-fr)

### Fonctions internes : de l’appel au résultat

Affiche un texte visible seulement par vous au-dessus d’un objet chargé, par exemple une cible sélectionnée ou un avertissement sur votre personnage. Ce n’est ni une parole ni un message en bas de l’écran.

#### 1. ExecuteClientApiCompatibility

Serial de l’objet, pas son graphic/type ni une coordonnée. UO.CharPrint à trois arguments résout aussi self, lasttarget et les noms d’objets enregistrés. SenderID de UO.ClientPrintEx exige un nombre tel que UO.Hex2Int(UO.GetSerial("self")), sans résolution des alias textuels.

UO.CharPrint(color, msg) choisit votre personnage, UO.CharPrint(id, color, msg) l’objet indiqué. Les deux utilisent la police 3. UO.ClientPrintEx exige les quatre arguments : SenderID, Color, Font, Text.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CharPrintEx

Hue UO, pas RGB. Utilise les 16 bits de poids faible, par exemple 0x0044. -1 devient 0xFFFF, pas « toute couleur ». ConColor n’intervient pas. Indice de police UO, pas une taille en points ni une police Windows. Limité à 0..255 ; la disponibilité dépend des fichiers du jeu. Les exemples utilisent 3.

L’objet doit exister dans le monde chargé et ne pas être détruit. Un texte vide ou une cible absente n’est pas dessiné. La commande ne charge aucun objet depuis le serveur. Le serveur et les autres joueurs ne reçoivent rien. Sans fenêtre graphique, cette étiquette n’est pas visible ; utilisez le journal système du gestionnaire pour les diagnostics.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CharPrintEx`.

#### 3. Print

Texte du message. Convertissez explicitement les nombres avec CStr ; noms et coordonnées ne sont pas remplacés automatiquement. Les guillemets délimitent le texte et ne sont pas envoyés.

Affiche un texte visible seulement par vous au-dessus d’un objet chargé, par exemple une cible sélectionnée ou un avertissement sur votre personnage. Ce n’est ni une parole ni un message en bas de l’écran.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `Print`.




## Exemples

### UO.ClientPrintEx — 1

```vb
# UO.ClientPrintEx — 1
#
# Affiche un texte visible seulement par vous au-dessus d’un objet chargé, par exemple une cible
# sélectionnée ou un avertissement sur votre personnage. Ce n’est ni une parole ni un message en
# bas de l’écran.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # La forme courte affiche Ready au-dessus de vous. ClientPrintEx obtient le serial avec
    # UO.Hex2Int(UO.GetSerial("self")) et précise la police 3. Aucun mode de jeu n’est activé.
    # GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au
    # nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.

    UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready")
END SUB
```

**Explication des paramètres et du déroulement:**

- La forme courte affiche Ready au-dessus de vous. ClientPrintEx obtient le serial avec UO.Hex2Int(UO.GetSerial("self")) et précise la police 3. Aucun mode de jeu n’est activé.
- GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.

### UO.ClientPrintEx — 2

```vb
# UO.ClientPrintEx — 2
#
# Affiche un texte visible seulement par vous au-dessus d’un objet chargé, par exemple une cible
# sélectionnée ou un avertissement sur votre personnage. Ce n’est ni une parole ni un message en
# bas de l’écran.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # target est le serial de la dernière cible. Zéro signifie que cet exemple n’a rien à étiqueter.
    # Selected target est une légende locale : aucune attaque ni réponse au curseur de ciblage du
    # serveur.
    # GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au
    # nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.

    VAR target = UO.Hex2Int(UO.GetSerial("lasttarget"))
    IF target <> 0 THEN
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- target est le serial de la dernière cible. Zéro signifie que cet exemple n’a rien à étiqueter. Selected target est une légende locale : aucune attaque ni réponse au curseur de ciblage du serveur.
- GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.

### UO.ClientPrintEx — 3

```vb
# UO.ClientPrintEx — 3
#
# Affiche un texte visible seulement par vous au-dessus d’un objet chargé, par exemple une cible
# sélectionnée ou un avertissement sur votre personnage. Ce n’est ni une parole ni un message en
# bas de l’écran.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # ShowWeightWarning est entièrement définie ci-dessous. Elle compare le poids à une limite
    # positive connue et avertit au-dessus du personnage seulement en surcharge. Aucun objet n’est
    # jeté ; CStr convertit le poids en texte.
    # GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au
    # nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.

    ShowWeightWarning(UO.Weight(), UO.MaxWeight())
END SUB

SUB ShowWeightWarning(weight, maximum)
    IF maximum > 0 AND weight >= maximum THEN
        UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + CStr(weight))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ShowWeightWarning est entièrement définie ci-dessous. Elle compare le poids à une limite positive connue et avertit au-dessus du personnage seulement en surcharge. Aucun objet n’est jeté ; CStr convertit le poids en texte.
- GetSerial renvoie du texte hexadécimal. Hex2Int le convertit en Integer avant comparaison au nombre 0. Ne comparez pas directement la chaîne "0x00000000" à l’entier 0.

---

[ru](API-UO-ClientPrintEx) · [en](API-UO-ClientPrintEx-en) · [uk](API-UO-ClientPrintEx-uk) · [de](API-UO-ClientPrintEx-de) · [fr](API-UO-ClientPrintEx-fr) · [it](API-UO-ClientPrintEx-it) · [es](API-UO-ClientPrintEx-es) · [zh-tw](API-UO-ClientPrintEx-zh-tw) · [ja](API-UO-ClientPrintEx-ja) · [ko](API-UO-ClientPrintEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
