# UO.BookSetHeader

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sets the title and author of the open editable book.

## Exact syntax

```text
UO.BookSetHeader(Title:Any, Author:Any) -> Unit
```

## Parameters

- `Title` — Title: the command and graphical editor retain the first 47 characters.
- `Author` — Author: the first 29 characters are retained.

## Returns

Unit: no returned value. This requests a write; it is neither TRUE/FALSE nor server confirmation. The server may refuse editing.

## Behavior

- First open the intended book through a game action. These commands select the most recently opened book; they do not accept its ID. With several books, check which one is current. Get reads loaded data and does not request a missing page.
- The manager stores book content in the session, including without graphics. Closing and reopening the game view retains the book and draft. Closing the book itself removes it from open books; disconnecting clears server books.
- Only editable books accept writes. Invalid pages and excessive text are rejected. BookSetText validates every page before sending any, so an invalid later page causes no partial write.

### Internal functions: from call to result

The server sends header/page count and then page content. SessionBooks validates each entire packet, retains data and updates its view. Basic selects the last book through the bridge; SessionBook reads local lines or validates a write and sends the book packet. ModernBookGump displays the same data and preserves drafts when graphics detach.

#### 1. GetOpenBook

First open the intended book through a game action. These commands select the most recently opened book; they do not accept its ID. With several books, check which one is current. Get reads loaded data and does not request a missing page.

The manager stores book content in the session, including without graphics. Closing and reopening the game view retains the book and draft. Closing the book itself removes it from open books; disconnecting clears server books.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetOpenBook`.

#### 2. SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*

Only editable books accept writes. Invalid pages and excessive text are rejected. BookSetText validates every page before sending any, so an invalid later page causes no partial write.

Unit: no returned value. This requests a write; it is neither TRUE/FALSE nor server confirmation. The server may refuse editing.

Project source: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; function `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

The helper is fully included. Its TRUE only reports that its local check and call ran; it does not confirm server storage.


## Examples

### Direct use

```vb
# Direct use
#
# Sets the title and author of the open editable book.
#
# Unit: no returned value. This requests a write; it is neither TRUE/FALSE nor server
# confirmation. The server may refuse editing.

SUB Main()
    # All examples assume the intended book is open, required pages are loaded, and writes use an
    # editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text
    # are illustrative.

    UO.BookSetHeader("Mining route", "Alice")
END SUB
```

**Parameter and execution notes:**

- All examples assume the intended book is open, required pages are loaded, and writes use an editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text are illustrative.

### Practical scenario

```vb
# Practical scenario
#
# Sets the title and author of the open editable book.
#
# Unit: no returned value. This requests a write; it is neither TRUE/FALSE nor server
# confirmation. The server may refuse editing.

SUB Main()
    # All examples assume the intended book is open, required pages are loaded, and writes use an
    # editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text
    # are illustrative.

    VAR route = "Northern mine"
    VAR author = "Alice"
    UO.BookSetHeader("Route: " + route, author)
END SUB
```

**Parameter and execution notes:**

- All examples assume the intended book is open, required pages are loaded, and writes use an editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text are illustrative.

### Complete helper function

```vb
# Complete helper function
#
# Sets the title and author of the open editable book.
#
# Unit: no returned value. This requests a write; it is neither TRUE/FALSE nor server
# confirmation. The server may refuse editing.

SUB Main()
    # All examples assume the intended book is open, required pages are loaded, and writes use an
    # editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text
    # are illustrative.
    # The helper is fully included. Its TRUE only reports that its local check and call ran; it does
    # not confirm server storage.

    VAR requested = SetNotebookHeader("Supply list", "Alice")
END SUB

FUNCTION SetNotebookHeader(title, author)
    IF Len(title) > 47 OR Len(author) > 29 THEN
        RETURN FALSE
    END IF
    UO.BookSetHeader(title, author)
    RETURN TRUE
END FUNCTION
```

**Parameter and execution notes:**

- All examples assume the intended book is open, required pages are loaded, and writes use an editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text are illustrative.
- The helper is fully included. Its TRUE only reports that its local check and call ran; it does not confirm server storage.

[Русский](API-UO-BookSetHeader) · [English](API-UO-BookSetHeader-en) · [Українська](API-UO-BookSetHeader-uk) · [Deutsch](API-UO-BookSetHeader-de) · [Français](API-UO-BookSetHeader-fr) · [Italiano](API-UO-BookSetHeader-it) · [Español](API-UO-BookSetHeader-es) · [繁體中文](API-UO-BookSetHeader-zh-tw) · [日本語](API-UO-BookSetHeader-ja) · [한국어](API-UO-BookSetHeader-ko)
