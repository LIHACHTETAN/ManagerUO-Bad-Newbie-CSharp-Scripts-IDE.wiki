# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée un flux binaire vide en mémoire pour les instructions compatibles, telles que HTTP_Get(URL,stream).

## Syntaxe exacte

```text
MemoryStream() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Object MemoryStream, pas Array et pas une chaîne. Ses méthodes : Length()/Position() renvoient la taille/position du Integer en octets ; ReadByte() - 0..255 ou -1 à la fin ; ToArray() - Array Integer-octets. Clear(), Rewind(), SaveToFile(fileName) renvoient Unit.

## Comportement

- Il n'y a aucun paramètre de constructeur. Clear réinitialise la longueur et la position ; Rewind place une position sur 0 ; ReadByte l'avance d'un octet en cas de succès.
- ToArray crée une copie de tous les octets quelle que soit la position de lecture. SaveToFile(fileName) écrit entièrement ces octets dans le fichier spécifié, remplaçant le contenu précédent. Le dossier parent doit exister.
- Deux MemoryStream() distincts sont des objets différents même avec les mêmes octets. L'affectation à une deuxième variable préserve une référence au même objet.

### Fonctions internes : paramètres, état et implémentation réelle

La création de MemoryStream et les opérations ultérieures des exemples sont analysées. Le constructeur crée un flux vide ; WriteLn et ReadNumber sont alors appelés explicitement sur l'objet.

#### 1. MemoryStream

Crée un flux binaire vide en mémoire pour les instructions compatibles, telles que HTTP_Get(URL,stream). Il n'y a aucun paramètre de constructeur. Clear réinitialise la longueur et la position ; Rewind place une position sur 0 ; ReadByte l'avance d'un octet en cas de succès. ToArray crée une copie de tous les octets quelle que soit la position de lecture. SaveToFile(fileName) écrit entièrement ces octets dans le fichier spécifié, remplaçant le contenu précédent. Le dossier parent doit exister. Deux MemoryStream() distincts sont des objets différents même avec les mêmes octets. L'affectation à une deuxième variable préserve une référence au même objet.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `MemoryStream`.

#### 2. MemoryStreamObject

La méthode `MemoryStreamObject` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; fonction `MemoryStreamObject`.

Le résultat de la commande externe est Object MemoryStream, pas Array ni une chaîne. Ses méthodes : Length()/Position() renvoient la taille/position du Integer en octets ; ReadByte() - 0..255 ou -1 à la fin ; ToArray() - Array Integer-octets. Clear(), Rewind(), SaveToFile(fileName) renvoient Unit.


## Exemples

### Rechercher un flux vide

```vb
# Rechercher un flux vide
#
# Crée un flux binaire vide en mémoire pour les instructions compatibles, telles que
# HTTP_Get(URL,stream).
#
# Object MemoryStream, pas Array et pas une chaîne. Ses méthodes : Length()/Position() renvoient
# la taille/position du Integer en octets ; ReadByte() - 0..255 ou -1 à la fin ; ToArray() -
# Array Integer-octets. Clear(), Rewind(), SaveToFile(fileName) renvoient Unit.

SUB Main()
    # Il n’y a pas d’arguments ; le nouveau flux est vide.
    # Length() donne 0, ReadByte() donne -1. -1 n'est pas un octet valide.

    # Il n’y a pas d’arguments ; le nouveau flux est vide.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; le nouveau flux est vide.
- Length() donne 0, ReadByte() donne -1. -1 n'est pas un octet valide.

### Obtenir des données binaires par HTTP

```vb
# Obtenir des données binaires par HTTP
#
# Crée un flux binaire vide en mémoire pour les instructions compatibles, telles que
# HTTP_Get(URL,stream).
#
# Object MemoryStream, pas Array et pas une chaîne. Ses méthodes : Length()/Position() renvoient
# la taille/position du Integer en octets ; ReadByte() - 0..255 ou -1 à la fin ; ToArray() -
# Array Integer-octets. Clear(), Rewind(), SaveToFile(fileName) renvoient Unit.

SUB Main()
    # HTTP_Get reçoit URL et l'objet stream. Utilisez votre propre URL souhaité ; Une fois exécuté,
    # cet exemple accède au réseau.
    # ToArray renvoie une copie des octets, pas le texte décodé. La taille de 0 ne confirme pas en
    # soi une réponse réussie à HTTP ; prendre en compte le contrat HTTP_Get.

    # HTTP_Get reçoit URL et l'objet stream. Utilisez votre propre URL souhaité ; Une fois exécuté, cet exemple accède au réseau.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**Explication des paramètres et du déroulement:**

- HTTP_Get reçoit URL et l'objet stream. Utilisez votre propre URL souhaité ; Une fois exécuté, cet exemple accède au réseau.
- ToArray renvoie une copie des octets, pas le texte décodé. La taille de 0 ne confirme pas en soi une réponse réussie à HTTP ; prendre en compte le contrat HTTP_Get.

### Relisez le premier octet puis effacez

```vb
# Relisez le premier octet puis effacez
#
# Crée un flux binaire vide en mémoire pour les instructions compatibles, telles que
# HTTP_Get(URL,stream).
#
# Object MemoryStream, pas Array et pas une chaîne. Ses méthodes : Length()/Position() renvoient
# la taille/position du Integer en octets ; ReadByte() - 0..255 ou -1 à la fin ; ToArray() -
# Array Integer-octets. Clear(), Rewind(), SaveToFile(fileName) renvoient Unit.

SUB Main()
    # Après HTTP_Get, la présence d'octets est vérifiée avant lecture. Rewind renvoie la position au
    # début.
    # Les deux lectures du premier octet sont les mêmes ; Clear supprime toutes les données du flux
    # à la fin. L'objet lui-même reste disponible pour la prochaine demande.

    # Après HTTP_Get, la présence d'octets est vérifiée avant lecture. Rewind renvoie la position au début.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**Explication des paramètres et du déroulement:**

- Après HTTP_Get, la présence d'octets est vérifiée avant lecture. Rewind renvoie la position au début.
- Les deux lectures du premier octet sont les mêmes ; Clear supprime toutes les données du flux à la fin. L'objet lui-même reste disponible pour la prochaine demande.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
