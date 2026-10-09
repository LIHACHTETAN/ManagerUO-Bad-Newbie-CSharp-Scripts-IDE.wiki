# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

server menuの必要出現数には限りがあります。

## 正確な構文

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## パラメーター

- `delay` — Integer timeout (ミリ秒単位)、負の場合は 0 になります。 0でもチェックは1回行われます。
- `delayValue` — Integer timeout (ミリ秒単位)、負の場合は 0 になります。 0でもチェックは1回行われます。
- `menuCount` — オプションの出現数、最小 1;デフォルトは1。メニューの品数ではありません。
- `menuCountValue` — オプションの出現数、最小 1;デフォルトは1。メニューの品数ではありません。
- `blockMenu` — オプションのゼロ以外の数値は、条件が満たされた場合に menu を閉じます。 0 は彼から離れます。
- `blockMenuValue` — オプションのゼロ以外の数値は、条件が満たされた場合に menu を閉じます。 0 は彼から離れます。
- `menuName` — オプションの正確なタイトル。大文字と小文字は区別されます。空の場合は誰でも許可されます。
- `menuNameValue` — オプションの正確なタイトル。大文字と小文字は区別されます。空の場合は誰でも許可されます。
- `skillOrSerial` — オプションの最後の引数: TriggerWaitAction は、最初に serial という名前のスキルまたはオブジェクトを使用できます。デフォルトでは、0 はアクションを実行しません。

## 戻り値

Integer Boolean: 1 - 少なくとも menuCount の異なる外観が確認され、最後のものには目的のタイトルが付いています。 0 - timeout。既存のメニューをすぐにカウントできます。

## 動作

- TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しい identity はカウンターを増やします。空の identity は前のメニューのメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。
- 境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitingForMenu

server menuの必要出現数には限りがあります。

TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しい identity はカウンターを増やします。空の identity は前のメニューのメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitingForMenu`.

#### 2. TriggerWaitAction

TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しい identity はカウンターを増やします。空の identity は前のメニューのメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。

境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

Integer Boolean: 1 - 少なくとも menuCount の異なる外観が確認され、最後のものには目的のタイトルが付いています。 0 - timeout。既存のメニューをすぐにカウントできます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLastMenuCaption`.

境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# server menuの必要出現数には限りがあります。
#
# Integer Boolean: 1 - 少なくとも menuCount の異なる外観が認識され、最後のものが望ましいものになっています。
# タイトル; 0 - timeout。既存のメニューをすぐにカウントできます。

Sub Main()
    # server menuの必要出現数には限りがあります。

    # server menuの必要出現数には限りがあります。
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**パラメーターと実行の説明:**

- server menuの必要出現数には限りがあります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# server menuの必要出現数には限りがあります。
#
# Integer Boolean: 1 - 少なくとも menuCount の異なる外観が認識され、最後のものが望ましいものになっています。
# タイトル; 0 - timeout。既存のメニューをすぐにカウントできます。

Sub Main()
    # TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しい identity はカウンターを増やします。空の
    # identity は前のメニューのメモリをリセットするため、閉じたり再度開いたりした後も同じメニューを実行できます。
    # もう一度数えます。

    # TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しい identity はカウンターを増やします。空の identity は前のメニューのメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**パラメーターと実行の説明:**

- TriggerWaitAction が GetLastMenuIdentity を読み取った後。新しい identity はカウンターを増やします。空の identity は前のメニューのメモリをリセットするため、閉じたり再度開いたりした後に同じメニューを再度カウントできます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# server menuの必要出現数には限りがあります。
#
# Integer Boolean: 1 - 少なくとも menuCount の異なる外観が認識され、最後のものが望ましいものになっています。
# タイトル; 0 - timeout。既存のメニューをすぐにカウントできます。

Sub Main()
    # 境界 count は、新しい identity でのみチェックされます。一致する場合、blockMenu は閉じます
    # menu。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

    # 境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**パラメーターと実行の説明:**

- 境界 count は、新しい identity でのみチェックされます。と が一致する場合、blockMenu は menu を閉じます。チェック Wait から 25 ms の間。ヘッダーは substring ではなく、Ordinal によってチェックされます。

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
