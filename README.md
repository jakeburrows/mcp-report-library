# MCPレポート ライブラリ（Meltwater CA Japan）

Meltwater MCPで作成したレポートを、業種・部署・ユースケースなどで絞り込んで開ける、静的な一覧ページです。ビルド不要で、GitHub Pagesにそのまま公開できます。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `index.html` | ページ本体（検索・絞り込み・カード表示） |
| `reports.json` | レポート一覧のデータ。**追加はここだけ** |
| `assets/` | ロゴ・サムネイル画像 |
| `README.md` | このファイル |

## レポートを追加する

`reports.json` の配列の末尾に、オブジェクトを1つ追加します（最後の要素以外はカンマ区切り）。

```json
{
  "id": "brand-usecase-002",
  "title": "○○ ブランドモニタリング MCPレポート",
  "brand": "○○",
  "industry": "小売",
  "department": "マーケティング・PR",
  "use_case": "ブランドモニタリング",
  "market": "日本",
  "language": "日本語",
  "date_added": "2026-12-10",
  "description": "一行の説明です。",
  "url": "https://app.meltwater.com/a/artifact/mira/sh_xxxxxxxx",
  "logo": "assets/logos/brand-slug.svg",
  "thumbnail": "",
  "tags": ["タグ1", "タグ2"]
}
```

| 項目 | 必須 | 説明 |
|---|---|---|
| `id` | ○ | 重複しない文字列 |
| `title` | ○ | カードの見出し |
| `brand` | | ブランド・企業名（ロゴ未設定時にカード画像へ大きく表示） |
| `industry` / `department` / `use_case` / `market` / `language` | | 絞り込みの選択肢。**表記を揃えてください**（例：「小売」と「リテール」を混在させない）。新しい値を入れると、選択肢に自動で追加されます |
| `date_added` | | `YYYY-MM-DD`。並び順に使用 |
| `description` | | 一行の説明 |
| `url` | ○ | レポートのURL（新しいタブで開きます） |
| `logo` | | ブランドロゴのパス（例 `assets/logos/ray-ban.svg`）。カード画像に使います。**できる限り入れてください** |
| `thumbnail` | | 任意。レポート画面のスクリーンショットなど（現状カード画像には使いません） |
| `tags` | | 検索に使うキーワードの配列 |

### ロゴの入れ方

1. Google 画像検索や公式サイト、Wikimedia Commons などで、そのレポートの対象ブランドのロゴを探す。
2. 公式のワードマークを優先する。背景が透明な SVG または PNG（トレードマークの改変はしない）。
3. `assets/logos/<slug>.svg` または `.png` として保存する。スラッグは英小文字とハイフン（例：`ray-ban.svg`、`sony.svg`）。
4. `reports.json` の該当エントリに `"logo": "assets/logos/<slug>.svg"` を書く。
5. `logo` が空の場合、カード画像はブランド名（なければタイトル）のタイルになります。

追加後はJSONの書式（カンマ・引用符）を確認してください。例：`python3 -m json.tool reports.json`

## 公開（GitHub Pages）

リポジトリ直下に `index.html` / `reports.json` / `README.md` / `assets/` を置き、Settings → Pages で Branch を `main`、Folder を `/ (root)` にします。公開URLは `https://jakeburrows.github.io/mcp-report-library/` です。

## ローカルで確認する

`index.html` は `reports.json` を読み込むため、ファイルを直接開くのではなく、次のようにサーバー経由で開いてください。

```
python3 -m http.server 8000
# http://localhost:8000/ を開く
```

## 注意

- レポートのリンク先（Meltwater Mira や Claude のアーティファクト）は、閲覧にサインインが必要な場合があります。
- ページには `noindex` を設定しています。社内共有用です。
