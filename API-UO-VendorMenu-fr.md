# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Utilise un vendeur ou enregistre un menu hook permanent.

## Syntaxe exacte

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## Paramètres

- `vendor` — Formulaire avec un argument : serial/alias de l'objet vendeur.
- `menu` — Un formulaire avec deux arguments : un titre et un élément menu, tous deux sous forme de texte. Il s'agit d'une opération différente ; le premier argument n'est pas serial.
- `choice` — Un formulaire avec deux arguments : un titre et un élément menu, tous deux sous forme de texte. Il s'agit d'une opération différente ; le premier argument n'est pas serial.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie hook itérable.
- N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.
- Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Utilise un vendeur ou enregistre un menu hook permanent.

Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie hook itérable.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie hook itérable.

N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AddMenuHook`.

#### 3. UseObject

N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

#### 4. ProcessMenuHooks

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Origine du projet: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; fonction `TrySelectYokoItem`.

#### 6. Select

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Pour les formes menu/choice, le manager choisit le premier menu dont le titre contient prompt sans tenir compte de la casse ; SessionMenu choisit le premier élément dont le nom contient choice de la même façon. Le texte vide correspond à tout ; le texte numérique est un fragment de nom, pas un indice. Une sélection réussie envoie la réponse et ferme le menu local. Un hook unique n’est retiré qu’après réussite ; un hook persistant reste.

Origine du projet: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; fonction `Select`.

N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Utilise un vendeur ou enregistre un menu hook permanent.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Utilise un vendeur ou enregistre un menu hook permanent.

    # Utilise un vendeur ou enregistre un menu hook permanent.
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Utilise un vendeur ou enregistre un menu hook permanent.

### Option explicite

```vb
# Option explicite
#
# Utilise un vendeur ou enregistre un menu hook permanent.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Un argument appelle bridge.UseObject. Deux arguments appellent
    # bridge.AddMenuHook(menu,choice,true), où true signifie hook répétable.

    # Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie hook itérable.
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**Explication des paramètres et du déroulement:**

- Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie hook itérable.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Utilise un vendeur ou enregistre un menu hook permanent.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ;
    # Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.

    # N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**Explication des paramètres et du déroulement:**

- N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; Le hook enregistré est valable pour les menus applicables suivants jusqu'à son annulation.

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
