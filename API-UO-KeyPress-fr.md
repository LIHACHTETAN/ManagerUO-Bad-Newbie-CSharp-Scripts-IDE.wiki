# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Synthétise un ou plusieurs pressages virtual-key.

## Syntaxe exacte

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Paramètres

- `key` — Integer virtual-key Windows, réduit à byte. Ce n'est pas une chaîne de caractères, ni ID target.
- `count` — Nombre de répétitions facultatif, 1 par défaut. 0/négatif - pas de pression ni d'attente.
- `delay` — Une pause facultative d'une milliseconde après chaque appui, y compris le dernier ; par défaut 105. Transmis par bridge.Wait sans autre restriction par cette fonction.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Press transmet tous les formulaires à KeyPress. KeyPress exécute le cycle count>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/haut.
- Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. KeyPress

Synthétise un ou plusieurs pressages virtual-key.

Press transmet tous les formulaires à KeyPress. KeyPress exécute le cycle count>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/haut.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `KeyPress`.

#### 2. KeyPress

Press transmet tous les formulaires à KeyPress. KeyPress exécute le cycle count>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/haut.

Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `KeyPress`.

#### 3. KeyPress

Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `KeyPress`.

#### 4. RequireGameInput

Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequireGameInput`.

Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Synthétise un ou plusieurs pressages virtual-key.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Synthétise un ou plusieurs pressages virtual-key.

    # Synthétise un ou plusieurs pressages virtual-key.
    UO.KeyPress(0x70)
End Sub
```

**Explication des paramètres et du déroulement:**

- Synthétise un ou plusieurs pressages virtual-key.

### Option explicite

```vb
# Option explicite
#
# Synthétise un ou plusieurs pressages virtual-key.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Press transmet tous les formulaires à KeyPress. KeyPress exécute le cycle count>0 : bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/haut.

    # Press transmet tous les formulaires à KeyPress. KeyPress exécute le cycle count>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/haut.
    UO.KeyPress(0x70, 2, 250)
End Sub
```

**Explication des paramètres et du déroulement:**

- Press transmet tous les formulaires à KeyPress. KeyPress exécute le cycle count>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/haut.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Synthétise un ou plusieurs pressages virtual-key.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput lance
    # erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur ne le fait pas
    # revient.

    # Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Explication des paramètres et du déroulement:**

- Nécessite un graphique ouvert ClassicUO avec focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
