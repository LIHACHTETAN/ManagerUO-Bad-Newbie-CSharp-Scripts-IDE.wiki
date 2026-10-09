# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

セル内の現在のカードのフラット static レコードを読み取ります。

## 正確な構文

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## パラメーター

- `X` — Integer セルの世界座標。
- `Y` — Integer セルの世界座標。
- `WorldNum` — Integer 現在のカード番号。別のマップはロードされず、空の配列が返されます。

## 戻り値

Array Integer、トリプレット [graphic、Z、hue、graphic、Z、hue、...]。カードがありません/不一致 WorldNum は空の配列です。

## 動作

- Bridge.GetStaticTiles には、セルの TNext チェーンからの Static、Multi、および Item が含まれます。 Landは除きます。これは、Pascal レコードやネストされた 3 要素レコードの配列ではありません。
- レコード数 = GetArrayLength(result)/3。ダウンロードされたデータのみが読み取られます。サーバーに対する未知のジオメトリのリクエストはありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

セル内の現在のカードのフラット static レコードを読み取ります。

Bridge.GetStaticTiles には、セルの TNext チェーンからの Static、Multi、および Item が含まれます。 Landは除きます。これは、Pascal レコードやネストされた 3 要素レコードの配列ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles には、セルの TNext チェーンからの Static、Multi、および Item が含まれます。 Landは除きます。これは、Pascal レコードやネストされた 3 要素レコードの配列ではありません。

Array Integer、トリプレット [graphic、Z、hue、graphic、Z、hue、...]。カードがありません/不一致 WorldNum は空の配列です。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetStaticTiles`.

レコード数 = GetArrayLength(result)/3。ダウンロードされたデータのみが読み取られます。サーバーに対する未知のジオメトリのリクエストはありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# セル内の現在のカードのフラット static レコードを読み取ります。
#
# Array Integer、トリプレット [graphic、Z、hue、graphic、Z、hue、...]。カードの紛失/不一致
# WorldNum は空の配列です。

Sub Main()
    # セル内の現在のカードのフラット static レコードを読み取ります。

    # セル内の現在のカードのフラット static レコードを読み取ります。
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**パラメーターと実行の説明:**

- セル内の現在のカードのフラット static レコードを読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# セル内の現在のカードのフラット static レコードを読み取ります。
#
# Array Integer、トリプレット [graphic、Z、hue、graphic、Z、hue、...]。カードの紛失/不一致
# WorldNum は空の配列です。

Sub Main()
    # Bridge.GetStaticTiles には、セルの TNext チェーンからの Static、Multi、および Item が含まれます。 Landは除きます。
    # これは、Pascal レコードやネストされた 3 要素レコードの配列ではありません。

    # Bridge.GetStaticTiles には、セルの TNext チェーンからの Static、Multi、および Item が含まれます。 Landは除きます。これは、Pascal レコードやネストされた 3 要素レコードの配列ではありません。
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge.GetStaticTiles には、セルの TNext チェーンからの Static、Multi、および Item が含まれます。 Landは除きます。これは、Pascal レコードやネストされた 3 要素レコードの配列ではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# セル内の現在のカードのフラット static レコードを読み取ります。
#
# Array Integer、トリプレット [graphic、Z、hue、graphic、Z、hue、...]。カードの紛失/不一致
# WorldNum は空の配列です。

Sub Main()
    # レコード数 = GetArrayLength(result)/3。ダウンロードされたデータのみが読み取られます。いいえ
    # サーバーへの不明なジオメトリのリクエスト。

    # レコード数 = GetArrayLength(result)/3。ダウンロードされたデータのみが読み取られます。サーバーに対する未知のジオメトリのリクエストはありません。
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**パラメーターと実行の説明:**

- レコード数 = GetArrayLength(result)/3。ダウンロードされたデータのみが読み取られます。サーバーに対する未知のジオメトリのリクエストはありません。

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
