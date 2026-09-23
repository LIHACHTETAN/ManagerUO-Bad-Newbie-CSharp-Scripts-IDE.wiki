# UO.BookGetPageText

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Books](UO-Topic-books)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads one page of the most recently opened book.

## Exact syntax

```text
UO.BookGetPageText(Page:Any) -> Any
```

## Parameters

- `Page` — One-based page number, not a book serial. The server supplies the page count.

## Returns

String: page lines separated by newlines, with trailing empty lines removed. Empty also means no open book, an unloaded page or an invalid number. It does not prove that a page exists or can be edited.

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

String: page lines separated by newlines, with trailing empty lines removed. Empty also means no open book, an unloaded page or an invalid number. It does not prove that a page exists or can be edited.

Project source: `src/ClassicUO.Client/Game/Managers/SessionBooks.cs`; function `SessionBooks.ReceiveHeader/ReceivePages; SessionBook.Yoko*`.

First open the intended book through a game action. These commands select the most recently opened book; they do not accept its ID. With several books, check which one is current. Get reads loaded data and does not request a missing page.


## Examples

### Direct use

```vb
# Direct use
#
# Reads one page of the most recently opened book.
#
# String: page lines separated by newlines, with trailing empty lines removed. Empty also means
# no open book, an unloaded page or an invalid number. It does not prove that a page exists or
# can be edited.

SUB Main()
    # All examples assume the intended book is open, required pages are loaded, and writes use an
    # editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text
    # are illustrative.

    VAR text = UO.BookGetPageText(1)
    IF text <> "" THEN
        UO.Print(text)
    END IF
END SUB
```

**Parameter and execution notes:**

- All examples assume the intended book is open, required pages are loaded, and writes use an editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text are illustrative.

### Practical scenario

```vb
# Practical scenario
#
# Reads one page of the most recently opened book.
#
# String: page lines separated by newlines, with trailing empty lines removed. Empty also means
# no open book, an unloaded page or an invalid number. It does not prove that a page exists or
# can be edited.

SUB Main()
    # All examples assume the intended book is open, required pages are loaded, and writes use an
    # editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text
    # are illustrative.

    VAR firstPage = UO.BookGetPageText(1)
    IF firstPage <> "" THEN
        UO.BookSetPageText(3, firstPage)
    END IF
END SUB
```

**Parameter and execution notes:**

- All examples assume the intended book is open, required pages are loaded, and writes use an editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text are illustrative.

### Complete helper function

```vb
# Complete helper function
#
# Reads one page of the most recently opened book.
#
# String: page lines separated by newlines, with trailing empty lines removed. Empty also means
# no open book, an unloaded page or an invalid number. It does not prove that a page exists or
# can be edited.

SUB Main()
    # All examples assume the intended book is open, required pages are loaded, and writes use an
    # editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text
    # are illustrative.

    ReplaceCampNote(2)
END SUB

SUB ReplaceCampNote(page)
    VAR text = UO.BookGetPageText(page)
    IF text = "Camp A" THEN
        UO.BookSetPageText(page, "Camp B")
    END IF
END SUB
```

**Parameter and execution notes:**

- All examples assume the intended book is open, required pages are loaded, and writes use an editable book. Numbers 1, 2 and 3 are page numbers; verify those pages exist. Names and text are illustrative.

[Русский](API-UO-BookGetPageText) · [English](API-UO-BookGetPageText-en) · [Українська](API-UO-BookGetPageText-uk) · [Deutsch](API-UO-BookGetPageText-de) · [Français](API-UO-BookGetPageText-fr) · [Italiano](API-UO-BookGetPageText-it) · [Español](API-UO-BookGetPageText-es) · [繁體中文](API-UO-BookGetPageText-zh-tw) · [日本語](API-UO-BookGetPageText-ja) · [한국어](API-UO-BookGetPageText-ko)
