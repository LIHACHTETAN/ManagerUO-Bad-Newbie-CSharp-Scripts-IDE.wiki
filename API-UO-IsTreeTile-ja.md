# UO.IsTreeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

セルの特性をローカル マップ データと照合してチェックします。

## 正確な構文

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```

## パラメーター

- `x` — Integer 現在のカードの X セル。画面ピクセルではなく世界座標。
- `y` — Integer 現在のカードの Y セル。画面ピクセルではなく世界座標。

## 戻り値

Integer Boolean: 1 — 条件に一致するオブジェクトが見つかりました。 0 - そのようなオブジェクトが存在しないか、セル/カードにアクセスできません。

## 動作

- AnyTileAt は、ロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: Static/Multi、StaticFilters.IsTree によって認識されます。
- このチェックでは、ローカルの tiledata/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. IsTreeTile

セルの特性をローカル マップ データと照合してチェックします。

AnyTileAt は、ロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: Static/Multi、StaticFilters.IsTree によって認識されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IsTreeTile`.

#### 2. IsTreeTile

AnyTileAt は、ロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: Static/Multi、StaticFilters.IsTree によって認識されます。

このチェックでは、ローカルの tiledata/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsTreeTile`.

#### 3. AnyTileAt

このチェックでは、ローカルの tiledata/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。

Integer Boolean: 1 — 条件に一致するオブジェクトが見つかりました。 0 - そのようなオブジェクトが存在しないか、セル/カードにアクセスできません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AnyTileAt`.

このチェックでは、ローカルの tiledata/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# セルの特性をローカル マップ データと照合してチェックします。
#
# Integer Boolean: 1 — 条件に一致するオブジェクトが見つかりました。 0 - そのようなオブジェクトが存在しないか、
# 携帯電話/カードは使用できません。

Sub Main()
    # セルの特性をローカル マップ データと照合してチェックします。

    # セルの特性をローカル マップ データと照合してチェックします。
    UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()))
End Sub
```

**パラメーターと実行の説明:**

- セルの特性をローカル マップ データと照合してチェックします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# セルの特性をローカル マップ データと照合してチェックします。
#
# Integer Boolean: 1 — 条件に一致するオブジェクトが見つかりました。 0 - そのようなオブジェクトが存在しないか、
# 携帯電話/カードは使用できません。

Sub Main()
    # AnyTileAt は、ロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: Static/Multi、
    # StaticFilters.IsTreeを認識しました。

    # AnyTileAt は、ロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: Static/Multi、StaticFilters.IsTree によって認識されます。
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsTreeTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**パラメーターと実行の説明:**

- AnyTileAt は、ロードされたセルの TNext チェーンをバイパスします。条件 IsTreeTile: Static/Multi、StaticFilters.IsTree によって認識されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# セルの特性をローカル マップ データと照合してチェックします。
#
# Integer Boolean: 1 — 条件に一致するオブジェクトが見つかりました。 0 - そのようなオブジェクトが存在しないか、
# 携帯電話/カードは使用できません。

Sub Main()
    # このチェックでは、ローカルの tiledata/フィルターについて説明します。採掘されたリソースの利用可能性を約束するものではありません。
    # マイニングの通行可能性、範囲、またはサーバーの許可。

    # このチェックでは、ローカルの tiledata/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsTreeTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsTreeTile(x, y))
End Sub
```

**パラメーターと実行の説明:**

- このチェックでは、ローカルの tiledata/フィルターについて説明します。マイニングされたリソースの可用性、国を越えた能力、範囲、またはマイニングのためのサーバー許可を約束するものではありません。

---

[ru](API-UO-IsTreeTile) · [en](API-UO-IsTreeTile-en) · [uk](API-UO-IsTreeTile-uk) · [de](API-UO-IsTreeTile-de) · [fr](API-UO-IsTreeTile-fr) · [it](API-UO-IsTreeTile-it) · [es](API-UO-IsTreeTile-es) · [zh-tw](API-UO-IsTreeTile-zh-tw) · [ja](API-UO-IsTreeTile-ja) · [ko](API-UO-IsTreeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
