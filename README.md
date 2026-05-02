# Flower Shop 來葉な — ウェブサイト

太宰府市通古賀の花屋「Flower Shop 來葉な」さん向けのウェブサイトです。

---

## 📁 フォルダ構成

```
kohana/
├── index.html          ← サイト本体（完成版）
├── images/             ← 写真を入れるフォルダ
│   ├── hero.jpg        ← ①ヒーロー（メイン写真・横長）
│   ├── about.jpg       ← ②About（縦長・お店の雰囲気）
│   ├── service1.jpg    ← ③花束
│   ├── service2.jpg    ← ④フラワーアレンジメント
│   ├── service3.jpg    ← ⑤季節のリース
│   ├── gallery1.jpg    ← ⑥ギャラリー大（横長・店内全体など）
│   ├── gallery2.jpg    ← ⑦ギャラリー小（正方形）
│   ├── gallery3.jpg    ← ⑧ギャラリー小（正方形）
│   └── gallery4.jpg    ← ⑨ギャラリー横長（作業風景など）
└── README.md
```

---

## 🌸 写真の集め方（5枚必要）

### おすすめソース

「さちの太宰府案内」ブログに、來葉なさんを取材した記事があります。
https://dazaifu-sachi.website/kohana/

ここに以下の写真があります：
- お店の外観写真 → **hero.jpg または about.jpg** に最適
- 花束の写真3枚 → **service1.jpg / service2.jpg / service3.jpg** に最適

### 写真を保存する手順

1. ブラウザでブログ記事を開く
2. 写真の上で **右クリック → 「画像を保存」** を選択
3. ファイル名を `hero.jpg` などに変更
4. `kohana/images/` フォルダに入れる

### 推奨サイズ

| ファイル名 | 用途 | 推奨サイズ |
|-----------|------|-----------|
| hero.jpg | ヒーローの大きな写真 | 横長（1600×900px推奨） |
| about.jpg | About セクション | 縦長（800×1200px推奨） |
| service1.jpg | 花束 | 縦長（800×1000px推奨） |
| service2.jpg | アレンジメント | 縦長（800×1000px推奨） |
| service3.jpg | リース | 縦長（800×1000px推奨） |
| gallery1.jpg | ギャラリー大（左の大きな写真） | 横長（1200×600px推奨） |
| gallery2.jpg | ギャラリー小（右上） | 正方形（600×600px推奨） |
| gallery3.jpg | ギャラリー小（右上） | 正方形（600×600px推奨） |
| gallery4.jpg | ギャラリー横長（右下） | 横長（1200×400px推奨） |

写真サイズが大きすぎる場合は https://squoosh.app/ で圧縮（300KB以下推奨）。

### 注意：著作権について

ブログから写真を借りる場合は、**実際にお店に納品する前にブログ運営者と來葉なさんの両方に許可を取る**ことを強くおすすめします。

理想は：
1. まずプレースホルダー（写真なし）の状態で営業に行く
2. お店に契約してもらえたら、お店から直接写真をもらう
3. その写真でサイトを完成させる

---

## 🚀 公開手順（cafe-komorebiと同じ流れ）

### STEP 1: GitHubにリポジトリ作成

1. https://github.com で「+」→「New repository」
2. Repository name: `kohana`
3. Public を選択 → Create

### STEP 2: ターミナルでプッシュ

```bash
cd ~/Desktop/kohana
git init
git add .
git commit -m "初回アップロード"
git remote add origin https://github.com/pawspot-toshie/kohana.git
git branch -M main
git push -u origin main
```

### STEP 3: Vercelでデプロイ

1. https://vercel.com でログイン
2. 「Add New」→「Project」→ `kohana` を Import
3. そのまま「Deploy」

→ 数十秒で `kohana.vercel.app` のようなURLで公開されます。

### STEP 4: 写真追加 / 更新

```bash
# 写真を images/ フォルダに入れた後
cd ~/Desktop/kohana
git add .
git commit -m "写真を追加"
git push
```

---

## ✏️ お店ごとに変更できる箇所

| 箇所 | 検索キーワード（Cmd+F）| 内容 |
|------|----------------------|------|
| 店名（タブ） | `<title>` | ブラウザのタブに表示 |
| 店名（ロゴ） | `nav-logo` | 画面上部のロゴ |
| 大見出し | `<h1>` | ヒーローの大きな文字 |
| キャッチコピー | `hero-tagline` | "心をつなぐ、贈り物。" |
| 電話番号 | `092-925-8232` | 2箇所あり |
| 住所 | `info-item` | 太宰府市の住所 |
| 商品名・価格 | `service-card` | 花束・アレンジ・リース |
| 口コミ | `review` | お客様の声 |

---

## 🌈 デザインの特徴

- **配色**: 紙の白（paper）・セージグリーン・ローズベージュの上品な3色
- **フォント**: Cormorant Garamond（英）+ Noto Serif JP（和）の格調高い組み合わせ
- **モバイル対応**: スマホでも美しく表示されるレスポンシブ設計
- **アニメーション**: スクロールに応じて要素がふわっと現れる演出

---

## 📞 営業に行くときのチェックリスト

- [ ] サイトのURLを名刺サイズのカードに印刷
- [ ] スマホでサイトを表示できる状態にしておく
- [ ] 月額管理費の見積（3,000〜5,000円程度）を準備
- [ ] 独自ドメインを使う場合の追加料金（年1,500円〜）を伝えられるように
- [ ] 写真を提供してもらえるかを確認
