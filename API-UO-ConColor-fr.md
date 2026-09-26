# UO.ConColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Définit le hue UO des prochains messages système de ce moteur de script.

## Syntaxe exacte

```text
UO.ConColor(color:Any) -> Unit
```

## Paramètres

- `color` — Hue UO, pas RGB. Nombre ou chaîne hexadécimale ; seuls les 16 bits de poids faible sont utilisés. Ce n’est pas un graphic/type. Les exemples choisissent 0x0044.

## Retour

Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du serveur.

## Comportement

- Affecte les prochains UO.ClientPrint, UO.AddToJournal et UO.AddToSystemJournal. Ne recolore pas les anciennes lignes, ne change ni SpeechHue du profil ni UO.Print sans couleur. Aucun getter de l’ancienne couleur ici : conservez votre hue normal dans une variable.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Fonctions internes : de l’appel au résultat

Définit le hue UO des prochains messages système de ce moteur de script.

#### 1. ConColor

Hue UO, pas RGB. Nombre ou chaîne hexadécimale ; seuls les 16 bits de poids faible sont utilisés. Ce n’est pas un graphic/type. Les exemples choisissent 0x0044.

Affecte les prochains UO.ClientPrint, UO.AddToJournal et UO.AddToSystemJournal. Ne recolore pas les anciennes lignes, ne change ni SpeechHue du profil ni UO.Print sans couleur. Aucun getter de l’ancienne couleur ici : conservez votre hue normal dans une variable.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ConColor`.

#### 2. SystemMessage

Affecte les prochains UO.ClientPrint, UO.AddToJournal et UO.AddToSystemJournal. Ne recolore pas les anciennes lignes, ne change ni SpeechHue du profil ni UO.Print sans couleur. Aucun getter de l’ancienne couleur ici : conservez votre hue normal dans une variable.

Utilise la couleur système de ce moteur de script : initialement 0x0440, modifiable avec UO.ConColor. L’entrée reste locale ; le nom n’implique aucun envoi au serveur.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SystemMessage`.




## Exemples

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Définit le hue UO des prochains messages système de ce moteur de script.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # 0x0044 devient la couleur de la prochaine ligne système. ConColor lui-même n’affiche rien.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0044 devient la couleur de la prochaine ligne système. ConColor lui-même n’affiche rien.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Définit le hue UO des prochains messages système de ce moteur de script.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # Print simple garde 0x03B2, tandis que AddToJournal utilise 0x0044. Les deux messages sont
    # locaux.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Explication des paramètres et du déroulement:**

- Print simple garde 0x03B2, tandis que AddToJournal utilise 0x0044. Les deux messages sont locaux.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Définit le hue UO des prochains messages système de ce moteur de script.
#
# Unit : aucune valeur renvoyée. Appelez sur une ligne séparée ; le résultat n’est ni
# True/False, ni un serial, ni une quantité. La fin de l’appel ne confirme aucune réponse du
# serveur.

SUB Main()
    # usualHue=0x0440 est une couleur normale choisie explicitement, pas une ancienne valeur lue.
    # TRY utilise temporairement 0x0035 ; FINALLY rétablit usualHue et la ligne suivante reprend la
    # couleur normale.

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**Explication des paramètres et du déroulement:**

- usualHue=0x0440 est une couleur normale choisie explicitement, pas une ancienne valeur lue. TRY utilise temporairement 0x0035 ; FINALLY rétablit usualHue et la ligne suivante reprend la couleur normale.

[Русский](API-UO-ConColor) · [English](API-UO-ConColor-en) · [Українська](API-UO-ConColor-uk) · [Deutsch](API-UO-ConColor-de) · [Français](API-UO-ConColor-fr) · [Italiano](API-UO-ConColor-it) · [Español](API-UO-ConColor-es) · [繁體中文](API-UO-ConColor-zh-tw) · [日本語](API-UO-ConColor-ja) · [한국어](API-UO-ConColor-ko)
