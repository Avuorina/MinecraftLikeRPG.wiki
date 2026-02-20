# Scoreboard and Tags

スコアボード・タグ・Storageの完全一覧です。

## 📊 スコアボード一覧

### ステータス系

| Objective | 型 | 説明 |
|---|---|---|
| `LV` | dummy | レベル |
| `LV_Base` | dummy | レベル（基準） |
| `EXP` | dummy | 経験値 |
| `nextEXP` | dummy | 次のレベルまでのEXP |
| `HP` | dummy | 現在HP |
| `MaxHP` | dummy | 最大HP |
| `HPRatio` | dummy | HP比率（表示用） |
| `HPRegen` | dummy | HP回復量 |
| `HPRegenTimer` | dummy | HP回復タイマー |
| `HPBarID` | dummy | HPバーID |
| `MP` | dummy | 現在MP |
| `MaxMP` | dummy | 最大MP |
| `MPRatio` | dummy | MP比率 |
| `PreviousMPRatio` | dummy | 前回のMP比率（変化検知用） |
| `MPRegen` | dummy | MP回復量 |
| `MPRegenTimer` | dummy | MP回復タイマー |
| `StatusPoint` | dummy | ステータスポイント |
| `STR` | dummy | 筋力 |
| `ATK` | dummy | 攻撃力 |
| `WeaponATK` | dummy | 武器攻撃力 |
| `DEF` | dummy | 防御力 |
| `AGI` | dummy | 瞬発力 |
| `INT` | dummy | 知力 |
| `SPD` | dummy | 速さ |
| `LUCK` | dummy | 幸運 |
| `GOLD` | dummy | ゴールド |
| `DropGold` | dummy | ドロップゴールド |

### システム系

| Objective | 型 | 説明 |
|---|---|---|
| `MobID` | dummy | MOB識別番号 |
| `Reach` | dummy | 武器リーチ（Reach/4 = ブロック数） |
| `Factor` | dummy | ステータス補正倍率 |
| `Progress` | dummy | 進行度 |
| `Random` | dummy | 乱数 |
| `Turn` | dummy | ターン |
| `Interval` | dummy | インターバル |
| `ParentID` | dummy | 親ID |
| `DmgReceived` | dummy | 受ダメージ |
| `SneakFrequency` | dummy | スニーク頻度 |
| `PortalCooldown` | dummy | タイマー統一用（PCタグと組み合わせ） |
| `Timer` | dummy | 内部タイマー |
| `_` | dummy | 一時保存用 |
| `Const` | dummy | 定数（`$100 Const` 等） |
| `Initialized` | dummy | 初期化フラグ |

### 検知系

| Objective | 型 | 説明 |
|---|---|---|
| `Kills` | `mob_kills` | MOBキル数 |
| `SneakTimer` | `sneak_time` | スニークタイマー |
| `DmgDealt` | `damage_dealt` | 与ダメージ |
| `Menu` | trigger | メニュースコア（`/trigger Menu set 1`） |

---

## 🏷️ タグ一覧

| タグ | 対象 | 用途 |
|---|---|---|
| `Init` | MOB | 召喚直後（初期化待ち）。`bank_manager:mob/summon/init` で削除 |
| `BankMob` | MOB | `bank:mob` 由来のMOB |
| `Enemy` | MOB | 敵MOB。チーム `ENEMY` に所属 |
| `Attacker` | Player | 攻撃発動者 |
| `Victim` | MOB | 攻撃を受けた対象 |
| `Hit` | MOB | 攻撃が当たったMOB |
| `PC` | Entity | PortalCooldown で自動削除される一時エンティティ |
| `check.Lclick` | Interaction | 左クリック検知用エンティティ |
| `Loot` | text_display | 報酬表示エンティティ |
| `HPBar` | text_display | MOBのHPバー表示エンティティ |
| `ShowDmgLog` | Player | ダメージログ表示フラグ |
| `SummonPos` | marker | `skill:summon` 用位置マーカー |

---

## 💾 Storage一覧

| Storage | 用途 | 主なフィールド |
|---|---|---|
| `bank:mob` | MOBデータ | `ID`, `Base`, `Costume`, `Status`, `Type`, `AI`, `temp` |
| `api:` | APIへの引数 | `Argument.ID` |
| `skill:` | スキル実行データ | `data` (Skill/Direction/Speed 等), `temp` |
| `player:` | プレイヤーデータ | `Health` |
| `global` | グローバル設定 | `Prefix.DEBUG/SUCCESS/INFO/WARN/ERROR` |

---

## ⚙️ 定数一覧 (`core:box`)

定数は `$数値 Const` 形式で定義されています。

```mcfunction
# 例
scoreboard players set $100 Const 100
scoreboard players set $10000 Const 10000
```

---

## 👥 チーム一覧

| チーム名 | 説明 |
|---|---|
| `ENEMY` | 敵MOB（displayName: "敵"） |
| `DEBUG` | デバッグ用（color: gray） |
