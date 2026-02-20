# MinecraftLikeRPG

Minecraft 1.21.11 のバニラ要素を活かした RPG データパックです。

## 📖 Wiki ページ一覧

| ページ | 内容 |
|---|---|
| [System-Flow](System-Flow) | 各システムのフロー図（Mermaid付き） |
| [Scoreboard-and-Tags](Scoreboard-and-Tags) | スコアボード・タグ・Storage一覧 |
| [MOB-List](MOB-List) | 登録済みMOB一覧と召喚フロー |
| [Skill-System](Skill-System) | スキルシステムの使い方・パラメータ |
| [Developer-Guide](Developer-Guide) | コーディング規約・技術情報 |

## 🎮 主な機能

- ✅ **MOB召喚システム** — ID指定で動的に召喚・レベル補正
- ✅ **プレイヤー攻撃** — 近距離(Interaction) / 遠距離(advancement) 二重検知
- ✅ **MOB被ダメージ・死亡** — ノックバック・EXP/GOLD計算・報酬表示
- ✅ **HP / MP 表示** — ハート表示・XPバー流用MPバー
- ✅ **MOB HPバー** — text_display によるHP可視化
- ✅ **レベルアップ・ステータス割り振り** — GUI経由でポイント配分
- ✅ **スキルシステム** — Motion / Summon / Attack / ChangeStatus 等
- 🔲 MOB AI システム（実装予定）

## 🚀 クイックスタート

```
# MOB召喚（デバッグ）
/function debug:summon/001.goblin

# プレイヤー初期化
/function player:setup

# デバッグ表示
/scoreboard objectives setdisplay sidebar HP
```

## ⚙️ システム構成

```
data/
├── core/          # 初期化・メインループ・定数
├── player/        # プレイヤー全般
├── skill/         # スキル実行
├── bank/          # MOBデータ定義
├── bank_manager/  # MOB処理（召喚・被ダメ・死亡）
├── mob_manager/   # MOB HPバー
├── api/           # APIエントリーポイント
├── lib/           # 共有ライブラリ
└── debug/         # デバッグ用
```

---

**バージョン**: v2.1 (mob_manager/HPバー実装)  
**License**: [WTFPL](../blob/main/LICENSE)
