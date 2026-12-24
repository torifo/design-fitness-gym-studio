---
name: design-fitness-gym-studio
description: "fitness gym / studio landing-page design study — 'studio' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'studio'-style fitness gym / studio site aesthetic. コワーキングにジムが内蔵された会員制スタジオ. fitness gym / studioの「studio」テーマLPのデザイン参照スキル。"
---

# design-fitness-gym-studio

A landing-page **design study** for a fictional **studio**-theme fitness gym / studio (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「studio」テーマのfitness gym / studio LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'studio'-style fitness gym / studio site — match its palette, typography and layout discipline.
- **JP:** 「studio」系のfitness gym / studioサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (`:root` in the `<style>` block), layout, markup, and a short vanilla JS block at the end. There is no separate CSS or JS file / 1 枚で完結。CSS の変数は `<style>` の `:root`、JS は末尾（別の CSS・JS ファイルは無い）
- `spec.md` — requirements, design decisions, button & layout rules / 仕様・設計判断・ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — what to carry into the next build / 次に作るときに効くこと
- `README.md` — brand context, series links and install guide / 店の背景と導入のしかた

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### デザイン要点
| 項目 | 採用 |
|------|------|
| 配色 | サンドベージュ `#f4efe6` + コンクリグレー `#c8c2b6` + 苔グリーン `#4f6b4a` + 墨黒 `#1a1a1a` + テラコッタ `#c4533a`。テラコッタは塗りと印だけに使い、文字は明るい地で `#a8442e`・墨の地で `#d9654b` |
| 書体 | Inter Tight（見出し・ボタン）/ Inter（欧文の本文）/ Noto Sans JP（和文）/ JetBrains Mono（時刻・番号・札）|
| 中核 | SVG フロアマップ（Work / Train / Recover の 3 ゾーン。店の印の駒が枠にはまる）+ 1 日タイムライン |
| CTA | "Book a Tour" 固定（"Join Now" は使わない・会員制） |
| ブレイクポイント | 1200px（図と札の下端をそろえる）/ 1025px（2 カラム）/ 960px（メニューを帯に並べる）/ 641px（写真を 2 列・縦長に）|

### ボタンと配置 / Buttons & layout
| 軸 | 採用 |
|---|---|
| ボタン | 標準＝16px・高さ 56px、小＝14px・高さ 48px の 2 つだけ。太さ 600、角丸 2px。塗りは最初の画面に 1 つ、ほかは墨の 1px 枠 |
| 頭の帯とメニュー | 高さ 64px（960px 以上は 72px）の 1 行。狭い画面は店名と「Menu」で、フロアマップと同じ区割りの `popover` が開く |
| 節の間隔 | 上下 72px（1025px 以上は 120px）。店名・見出し・札・写真の左端は 1 本の線 |
| 文字の大きさ | 本文 15px 以上、札と番号 12px 以上。平面図の字も画面で 12px 前後を保つ |
| その店らしい動き | フロアマップの駒。離すと近いゾーンの枠へばねで寄って止まる（手本は UI Moments の Snap Grid）。札・矢印キー・図を押しても動く |
| 写真 | 自然光・木・コンクリ・緑。説明文と 1 枚ずつ照らし、全部に `sepia(.16) saturate(.85)` を掛ける |

---

## How to apply / 適用方法
1. Reuse the custom properties in `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, content and photos.
3. Keep the palette, font pairing and layout discipline described above, and follow the rules below.

## 流用するときの決まり / Rules when reusing
- **駒は、選んだ札について動くだけ / The tile only follows the checked card:** 説明の札はラジオボタンにし、図の枠と同じ順に並べる。区割りを変えたら `.stage` の `--work-x`・`--train-x`・`--recover-x`・`--dock` を直す。頁の中で駒を使うのは 1 か所だけ。 / Make the cards radio buttons in the same order as the docks, update the four position variables when the plan changes, and use the tile once per page.
- **図の字は幅ごとに大きさを変える / Resize the plan's labels per width:** 縮めるだけにしない。狭い幅では細かい書き込み（`.s`・`.fine`）を外し、部屋の名前だけを 12px 前後で見せる。スマホでは図を帯の下に留める。 / Drop the fine labels on phones, keep room names around 12px, and pin the plan under the header so the tile stays in view.
- **テラコッタは塗りと印だけ / Terracotta is for fills and marks:** 文字には `--accent-ink`（明るい地）か `--accent-lt`（墨の地）を使う。影・グラデーション・ネオン色は足さない。 / Never set text in `--accent`; add no shadows, gradients or neon.
- **メニューは平面図の区割りで開く / The menu opens as a small floor plan:** 広い画面と同じ一覧を `popover` の 2 列の格子に並べ、2 つ目だけ縦に 2 段取る。項目を増減したら `nth-child` の色と段を見直す。 / Lay the same nav list out as rooms; recheck the `nth-child` colors and spans when items change.
- **写真は「働く場」から始める / Lead with the place to work:** 最初の 1 枚は机と人。白黒・筋肉を見せる写真・店名の写ったものは使わず、中身を目で見てから選ぶ。 / Open with desks and people working; no black-and-white, physique shots or visible brand names, and look at every photo before using it.
- **和文は文節で折る / Break Japanese between phrases:** 文を差し替えたら `<wbr>` を入れ直し、行の頭に来やすい「／」「×」の前に `&NoBreak;` を置く。 / Re-place `<wbr>` when the copy changes, and put `&NoBreak;` before `／` and `×`.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
