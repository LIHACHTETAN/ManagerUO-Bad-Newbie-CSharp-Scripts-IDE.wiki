# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la dernière cible tile enregistrée.

## Syntaxe exacte

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Paramètres

- `index` — Integer 0..3 en option : 0=graphic, 1=X, 2=Y, 3=Z. Hors de portée - 0. Sans index, la ligne de l'enregistrement entier est renvoyée.

## Retour

Sans arguments String "graphic X Y Z" avec champs décimaux ; avec index - Integer d'un champ. L'entrée manquante/courte est complétée par des zéros.

## Comportement

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un véritable graphic/coordonnée ou aucun champ.
- La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. LastTile

Lit la dernière cible tile enregistrée.

NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un véritable graphic/coordonnée ou aucun champ.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un véritable graphic/coordonnée ou aucun champ.

La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `NormalizeLastTile`.

#### 3. LastTile

La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.

Sans arguments String "graphic X Y Z" avec champs décimaux ; avec index - Integer d'un champ. L'entrée manquante/courte est complétée par des zéros.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `LastTile`.

La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit la dernière cible tile enregistrée.
#
# Sans arguments String "graphic X Y Z" avec champs décimaux ; avec index - Integer d'un champ.
# L'entrée manquante/courte est complétée par des zéros.

Sub Main()
    # Lit la dernière cible tile enregistrée.

    # Lit la dernière cible tile enregistrée.
    UO.Print(UO.LastTile())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit la dernière cible tile enregistrée.

### Option explicite

```vb
# Option explicite
#
# Lit la dernière cible tile enregistrée.
#
# Sans arguments String "graphic X Y Z" avec champs décimaux ; avec index - Integer d'un champ.
# L'entrée manquante/courte est complétée par des zéros.

Sub Main()
    # NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial.
    # La valeur 0 peut signifier un réel graphic/coordonnée ou aucun champ.

    # NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un véritable graphic/coordonnée ou aucun champ.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Explication des paramètres et du déroulement:**

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un véritable graphic/coordonnée ou aucun champ.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit la dernière cible tile enregistrée.
#
# Sans arguments String "graphic X Y Z" avec champs décimaux ; avec index - Integer d'un champ.
# L'entrée manquante/courte est complétée par des zéros.

Sub Main()
    # La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule.
    # WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.

    # La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Explication des paramètres et du déroulement:**

- La commande lit uniquement la cible tile enregistrée ; ne crée pas target et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise un contrôle de disponibilité d'enregistrement distinct.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
