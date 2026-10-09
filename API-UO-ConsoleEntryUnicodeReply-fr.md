# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Répond avec du texte au serveur actif prompt via MessageManager.SendServerPromptResponse.

## Syntaxe exacte

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## Paramètres

- `Text` — La valeur à convertir en chaîne. Une chaîne vide est envoyée comme réponse vide.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Les deux équipes sont envoyées à ReplyServerPrompt. Le type de package ASCII/Unicode est sélectionné en fonction de l'état enregistré server prompt ; Le nom de la commande ne force pas un codage séparé. S'il n'y a pas de prompt actif, le gestionnaire n'envoie pas de réponse.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Répond avec du texte au serveur actif prompt via MessageManager.SendServerPromptResponse. A ce stade, les `ReplyServerPrompt` sont appelés. Les deux équipes se dirigent vers ReplyServerPrompt. Le type de package ASCII/Unicode est sélectionné en fonction de l'état enregistré server prompt ; Le nom de la commande ne force pas un codage séparé. S'il n'y a pas de prompt actif, le gestionnaire n'envoie pas de réponse.

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

La méthode `ReplyServerPrompt` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

La méthode `SendServerPromptResponse` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; fonction `SendServerPromptResponse`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Répondre à prompt

```vb
# Répondre à prompt
#
# Répond avec du texte au serveur actif prompt via MessageManager.SendServerPromptResponse.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'envoi fait référence à la demande d'entrée actuelle du serveur.

    # L'envoi fait référence à la demande d'entrée actuelle du serveur.
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**Explication des paramètres et du déroulement:**

- L'envoi fait référence à la demande d'entrée actuelle du serveur.

### Réponse vide

```vb
# Réponse vide
#
# Répond avec du texte au serveur actif prompt via MessageManager.SendServerPromptResponse.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Un texte vide est envoyé au responsable sous forme de réponse vide.

    # Un texte vide est envoyé au responsable sous forme de réponse vide.
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**Explication des paramètres et du déroulement:**

- Un texte vide est envoyé au responsable sous forme de réponse vide.

### Réponse de la variable

```vb
# Réponse de la variable
#
# Répond avec du texte au serveur actif prompt via MessageManager.SendServerPromptResponse.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le nom de la variable n'affecte pas le format sélectionné server prompt.

    # Le nom de la variable n'affecte pas le format sélectionné server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom de la variable n'affecte pas le format sélectionné server prompt.

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
