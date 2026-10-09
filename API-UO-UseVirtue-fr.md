# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande l’application de la vertu.

## Syntaxe exacte

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Paramètres

- `VirtueName` — Le nom honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality n'est pas sensible à la casse, les espaces extérieurs étant supprimés ou le texte decimal ID 1..8.

## Retour

Integer Boolean : 1 - ID 1..8 valide envoyé via Send_InvokeVirtueRequest ; 0 - nom inconnu/ID invalide. Ceci n’est pas une confirmation de l’effet serveur.

## Comportement

- Les noms correspondent à ID : Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Cette fonction utilise int.TryParse, pas la conversion 0x.
- L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; ceci est déterminé par le serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande l’application de la vertu.

Les noms correspondent à ID : Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Cette fonction utilise int.TryParse, pas la conversion 0x.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

Les noms correspondent à ID : Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Cette fonction utilise int.TryParse, pas la conversion 0x.

Integer Boolean : 1 - ID 1..8 valide envoyé via Send_InvokeVirtueRequest ; 0 - nom inconnu/ID invalide. Ceci n’est pas une confirmation de l’effet serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseVirtue`.

L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; ceci est déterminé par le serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande l’application de la vertu.
#
# Integer Boolean : 1 - ID 1..8 valide envoyé via Send_InvokeVirtueRequest ; 0 —
# nom inconnu/ID invalide. Ceci n’est pas une confirmation de l’effet serveur.

Sub Main()
    # Demande l’application de la vertu.

    # Demande l’application de la vertu.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande l’application de la vertu.

### Option explicite

```vb
# Option explicite
#
# Demande l’application de la vertu.
#
# Integer Boolean : 1 - ID 1..8 valide envoyé via Send_InvokeVirtueRequest ; 0 —
# nom inconnu/ID invalide. Ceci n’est pas une confirmation de l’effet serveur.

Sub Main()
    # Les noms correspondent à ID : Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing cette fonction utilise int.TryParse, pas
    # Conversion 0x.

    # Les noms correspondent à ID : Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Cette fonction utilise int.TryParse, pas la conversion 0x.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Les noms correspondent à ID : Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Cette fonction utilise int.TryParse, pas la conversion 0x.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande l’application de la vertu.
#
# Integer Boolean : 1 - ID 1..8 valide envoyé via Send_InvokeVirtueRequest ; 0 —
# nom inconnu/ID invalide. Ceci n’est pas une confirmation de l’effet serveur.

Sub Main()
    # L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; c'est
    # définit le serveur.

    # L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; ceci est déterminé par le serveur.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; ceci est déterminé par le serveur.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
