# MeDCraft 公式サイト

**公開URL: https://medcraft-ut.github.io/**
リポジトリ: https://github.com/MeDCraft-UT/medcraft-ut.github.io

東京大学の学生プロジェクトチーム MeDCraft のウェブサイト。
フレームワークなしの静的サイト。ビルド不要でそのまま公開できる。

## 構成

```
index.html               親ページ（トップ）
projects/reach.html      子ページ：REACH
projects/kawasaki.html   子ページ：看護AI
assets/css/style.css     全ページ共通スタイル
assets/css/project.css   子ページ専用スタイル
assets/js/main.js        ナビ開閉・スクロール表示
assets/images/           画像置き場
STRUCTURE.md             構成の設計メモ
```

## ローカルで確認する

```
python3 -m http.server 8000
```

ブラウザで http://localhost:8000 を開く。

## 公開について

GitHub Pages で公開中。main ブランチのルートを配信している。

## 更新のしかた

ファイルを編集してから:

```
git add -A
git commit -m "内容を更新"
git push
```

push から1分ほどで https://medcraft-ut.github.io/ に反映される。

## メンバーを追加する

Organization https://github.com/MeDCraft-UT の Settings > People から招待する。
無料プランでも人数制限はない。Owner を複数人にしておくと、
代替わりのときにアカウントが宙に浮かない。

---

## 差し替えが必要な箇所

HTML 内の `TODO` コメントと、`.todo` クラスの付いた段落が差し替え対象。
以下のコマンドで残りを一覧できる。

```
grep -rn "TODO" index.html projects/
```

### 1. 朝日新聞（最優先）

`index.html` の press-band 内。記事本文の転載は著作権上できないため、
見出し・日付・リンクのみ掲載する方針にしてある。

- 記事の正式な見出し
- 掲載日（現在は 2025年9月4日 と仮置き。記事IDからの推定なので要確認）

同じ内容を Achievements セクションにも時系列で再掲しているため、
そちらの日付・文言も合わせて更新する。

### 2. プロジェクト内容

`projects/reach.html` と `projects/kawasaki.html`。両ページは同じ骨格。

| セクション | 入れるもの |
|---|---|
| ヒーロー | プロジェクトを一文で表すサブタイトル |
| Summary | 課題 / つくったもの / 現在の状況 |
| Background | 現場で見えたこと、ヒアリングでの実際の声 |
| Solution | 何をつくったか、機能3点 |
| Technology | 使用技術（不要な枠は削除する） |
| Process | 時系列の歩み |
| Results | 数値指標と実績 |
| Team | メンバーと協力機関 |
| Gallery | 写真3点とキャプション |

親ページ `index.html` のプロジェクトカードにも、
概要2行とタグ3つの差し替えが必要。

### 3. メンバー情報

`index.html` の Members セクション。
メンバー数・所属数・進行中プロジェクト数が `--` のままになっている。

### 4. 応募フォーム

連絡先メールアドレスは `medcraft.ut@gmail.com` で設定済み。
Join セクションとフッター（全3ページ）に掲載している。

応募フォーム（Google フォーム等）を用意したら、
`index.html` の `.join__actions` 内にボタンを追加し、
そちらを `btn--primary` にしてメールを `btn--ghost` に下げる。

### 5. 画像

`assets/images/` に以下を配置する。無い場合は自動的に非表示になり、
グラデーションの背景だけが残るのでレイアウトは崩れない。

| ファイル名 | 用途 | 推奨サイズ |
|---|---|---|
| `hero.jpg` | トップのメイン画像 | 1600×1200 |
| `ogp.jpg` | SNS シェア画像 | 1200×630 |
| `reach-cover.jpg` | REACH カード | 1200×675 |
| `kawasaki-cover.jpg` | 看護AIカード | 1200×675 |
| `reach-hero.jpg` | REACH ページ上部 | 1680×720 |
| `kawasaki-hero.jpg` | 看護AIページ上部 | 1680×720 |
| `reach-01〜03.jpg` | REACH ギャラリー | 1200×900 |
| `kawasaki-01〜03.jpg` | 看護AIギャラリー | 1200×900 |

`favicon.svg` は仮のロゴマーク。正式ロゴができたら差し替える。

---

## 仕様メモ

- **ダークモード**：OS 設定に追従する。`<html data-theme="light">` を
  `dark` にすると固定できる。
- **配色**：`assets/css/style.css` 冒頭の CSS 変数にまとまっている。
  ブランドカラーは `--brand`、朝日新聞バナーの暖色は `--press`。
- **英語版**：旧サイトが日英対応だったため、`/en/` を後から足せるよう
  リンクは全て相対パスにしてある。
- **アクセシビリティ**：スキップリンク、パンくず、`prefers-reduced-motion`
  対応済み。
