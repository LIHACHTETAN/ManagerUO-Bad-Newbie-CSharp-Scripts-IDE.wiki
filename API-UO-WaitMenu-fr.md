# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre jusqu'à trois menu hooks uniques.

## Syntaxe exacte

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## Paramètres

- `prompt` — Ligne du modèle d'en-tête server menu. Les paires sont transmises dans l'ordre en-tête, élément.
- `MenuCaption` — Ligne du modèle d'en-tête server menu. Les paires sont transmises dans l'ordre en-tête, élément.
- `prompt1` — Ligne du modèle d'en-tête server menu. Les paires sont transmises dans l'ordre en-tête, élément.
- `prompt2` — Ligne du modèle d'en-tête server menu. Les paires sont transmises dans l'ordre en-tête, élément.
- `prompt3` — Ligne du modèle d'en-tête server menu. Les paires sont transmises dans l'ordre en-tête, élément.
- `choice` — La ligne de sélection d'élément pour l'en-tête correspondant. Pas les boutons ID du gump classique.
- `ElementCaption` — La ligne de sélection d'élément pour l'en-tête correspondant. Pas les boutons ID du gump classique.
- `choice1` — La ligne de sélection d'élément pour l'en-tête correspondant. Pas les boutons ID du gump classique.
- `choice2` — La ligne de sélection d'élément pour l'en-tête correspondant. Pas les boutons ID du gump classique.
- `choice3` — La ligne de sélection d'élément pour l'en-tête correspondant. Pas les boutons ID du gump classique.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Chaque paire est transmise _manager.AddMenuHook(prompt, choice, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un hook jetable ; AutoMenu/VendorMenu à deux arguments utilise la constante hook.
- Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est dépensé par le manager avec un menu adapté ; le résultat de l'exécution par le serveur n'est pas renvoyé. Pour avoir un menu, utilisez WaitingMenu, pour hooks - MenuHookPresent.
- Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitMenu

Enregistre jusqu'à trois menu hooks uniques.

Chaque paire est transmise _manager.AddMenuHook(prompt, choice, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un hook jetable ; AutoMenu/VendorMenu à deux arguments utilise la constante hook.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitMenu`.

#### 2. WaitMenu

Chaque paire est transmise _manager.AddMenuHook(prompt, choice, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un hook jetable ; AutoMenu/VendorMenu à deux arguments utilise la constante hook.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitMenu`.

#### 3. ProcessMenuHooks

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Origine du projet: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; fonction `TrySelectYokoItem`.

#### 5. Select

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Origine du projet: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; fonction `Select`.

Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est dépensé par le manager avec un menu adapté ; le résultat de l'exécution par le serveur n'est pas renvoyé. Pour avoir un menu, utilisez WaitingMenu, pour hooks - MenuHookPresent.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre jusqu'à trois menu hooks uniques.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre jusqu'à trois menu hooks uniques.

    # Enregistre jusqu'à trois menu hooks uniques.
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre jusqu'à trois menu hooks uniques.

### Option explicite

```vb
# Option explicite
#
# Enregistre jusqu'à trois menu hooks uniques.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Chaque paire est transmise _manager.AddMenuHook(prompt, choice, false). Formulaires enregistrés -
    # Arguments 2/4/6. false désigne un hook unique ; AutoMenu/VendorMenu à deux arguments
    # utilisez la constante hook.

    # Chaque paire est transmise _manager.AddMenuHook(prompt, choice, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un hook jetable ; AutoMenu/VendorMenu à deux arguments utilise la constante hook.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**Explication des paramètres et du déroulement:**

- Chaque paire est transmise _manager.AddMenuHook(prompt, choice, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un hook jetable ; AutoMenu/VendorMenu à deux arguments utilise la constante hook.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre jusqu'à trois menu hooks uniques.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est dépensé par le manager avec un menu adapté ;
    # le résultat de l'exécution par le serveur n'est pas renvoyé. Pour avoir un menu, utilisez WaitingMenu, par exemple
    # hooks — MenuHookPresent.

    # Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est dépensé par le manager avec un menu adapté ; le résultat de l'exécution par le serveur n'est pas renvoyé. Pour avoir un menu, utilisez WaitingMenu, pour hooks - MenuHookPresent.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Explication des paramètres et du déroulement:**

- Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est dépensé par le manager avec un menu adapté ; le résultat de l'exécution par le serveur n'est pas renvoyé. Pour avoir un menu, utilisez WaitingMenu, pour hooks - MenuHookPresent.

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
