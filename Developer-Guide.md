# Developer Guide

開発者向けのコーディング規約・技術情報です。

## 📝 コーディング規約

### 命名規則

| 対象 | 規約 | 例 |
|---|---|---|
| 定数スコア | `$数値 Const` | `$100 Const`, `$10000 Const` |
| 一時スコア | `$変数名 _` または `&変数名 _` | `$KnockbackX _`, `&Dmg _` |
| スコアボード名 | snake_case | `MaxHP`, `HPRegen` |
| NBTフィールド | PascalCase | `Status.HPMax`, `Base.Entity` |
| マクロ変数 | 大文字 | `$(ID)`, `$(Speed)` |
| タグ | PascalCase | `BankMob`, `Enemy` |

### ファイル・フォルダ規約

- MOBデータ: `NNN.mob_name/` 形式（例: `001.goblin/`）
- Aliasは数字IDのみ（例: `alias/001/`）
- `summon/` のエントリファイルは `.mcfunction`（名前なし）

---

## 🏗️ システムアーキテクチャ

```
core:init / core:declare
    ↓ 初期化
core:tick (毎tick)
    ├── player:tick (全プレイヤー)
    │   ├── player:status/apply_player
    │   ├── player:status/hp/...
    │   ├── player:status/mp/...
    │   └── player:level/...
    ├── PC タグエンティティの PortalCooldown 減算
    └── player:hud/display
```

---

## 💾 データフロー

### MOB召喚フロー（Storage経由）

```
debug:summon/001.goblin
  → storage api: Argument.ID = "001"
  → api:mob/summon (バリデーション)
  → api:mob/core/summon
  → storage bank:mob ID = "001"
  → bank_manager:mob/summon/register with storage bank:mob
  → $function bank:mob/alias/$(ID)/register
  → bank:mob/001.goblin/register (storage bank:mob にデータ書き込み)
  → bank_manager:mob/trigger/summon/ with storage bank:mob
  → $function bank:mob/alias/$(ID)/summon
  → bank:mob/001.goblin/summon/ (summon zombie ~ ~ ~ {Tags:[Init]})
  → bank_manager:mob/summon/init (as @e[tag=Init])
```

---

## 🔑 重要な技術ポイント

### 1. マクロ変数は大文字
```mcfunction
# ✅ 正しい
$function bank:mob/alias/$(ID)/register

# ❌ 間違い
$function bank:mob/alias/$(id)/register
```

### 2. Storage名は正確に
```mcfunction
# ✅ 正しい
with storage bank:mob

# ❌ 間違い
with storage bank_mob:
with storage rpg_mob:
```

### 3. HPMaxフィールド名
```mcfunction
# ✅ 正しい
data modify storage bank:mob Status.HPMax set value 100

# ❌ 間違い
data modify storage bank:mob Status.MaxHP set value 100
```

### 4. PortalCooldown タイマー
一時エンティティには必ず `tag=PC` と `PortalCooldown` スコアをセットすること。
`core:tick` で自動削除される。

```mcfunction
tag @s add PC
scoreboard players set @s PortalCooldown 60  # 3秒後に削除
```

---

## 🛠️ 開発ツール

### MOB/アイテム自動生成

```powershell
cd datapacks/MOBgenerator

# MOB生成
python generate_mobs.py

# アイテム生成
python generate_items.py
```

データソース: Google Spreadsheet (ID: `1Muf5Hy6Zq1i8Rty1M26-5u13lalUBsuC-pVXNFXMoYM`)  
ローカルキャッシュ: `MOBgenerator/mobs.csv`

### デバッグコマンド

```
# スコアボード表示
/scoreboard objectives setdisplay sidebar HP

# ダメージログON
/tag @s add ShowDmgLog

# StorageのMOBデータ確認
/data get storage bank:mob

# デバッグEntityステータス表示
/summon text_display ~ ~2 ~ {Tags:["debug_status"]}
```

---

## 📚 参考プロジェクト

- [TUSB](https://github.com/TUSB/TheUnusualSkyBlock)
- [RPG-Datapack (HamaSSH)](https://github.com/HamaSSH/RPG-Datapack)
- [TheSkyBlessing](https://github.com/ProjectTSB/TheSkyBlessing)

---

## 📋 今後の実装予定

| 優先度 | タスク |
|---|---|
| 高 | MOB AI システム（blow / shoot / boss / fly） |
| 中 | 装備エンチャント効果 |
| 低 | スキルツリー |
