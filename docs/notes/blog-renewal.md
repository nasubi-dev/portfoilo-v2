# nasubi.dev をブログ特化に作り直す要件と計画

Linear: [NAS-156](https://linear.app/nasubi/issue/NAS-156)（2026-12-06 確定）

`nasubi.dev` のポートフォリオを公開停止し、記事だけを読む軽いブログに作り直す要件と実装の順番をまとめる。プロジェクト「nasubi ブログ」の作り直しイシューの正とする。

## 方針と範囲

- `about`・`products`・`qr-code` を削り、記事一覧と記事ページだけのビューワーにする
- 方針は「爆速で表示する」「AI に記事をすぐ渡せる」の 2 つ
- 詰まったところも書き、手順どおりに導入できることを売りにする
- デザインは [NAS-265](https://linear.app/nasubi/issue/NAS-265)（AI に作らせる UI の見た目をそろえる方法）のあとで当てる。それまでは素の見た目で進める
- このプロジェクトの実装ワーカーは Antigravity（Neon）で動かす

## 記事の管理と公開の流れ

- 記事の正は Obsidian vault の `blogs/`（`~/Documents/obisidian/blogs/`）に置く
- hime の下書き（[NAS-115](https://linear.app/nasubi/issue/NAS-115)）も `blogs/` に `status: draft` で置く
- リポジトリには同期スクリプトで `status: publish` の記事だけを取り込む
- 画像・動画は現行どおり Cloudflare R2（`content.nasubi.dev/assets/`）を流用する（[ai-native-rebuild.md](./ai-native-rebuild.md#今の公開の流れ)）

## AI 向けの出し方と OS の差

- 記事の先頭と末尾に「AI に投げるプロンプトをコピー」ボタンを置く
- AI が記事をそのまま読めるよう、次の 3 つを用意する
  - 記事ごとの `/posts/<slug>.md`（[ai-native-rebuild.md](./ai-native-rebuild.md#部品ごとの流用) の `src/pages/[...path].md.ts` を流用）
  - `/llms.txt`
  - 記事ページの `<link rel="alternate" type="text/markdown" href="/posts/<slug>.md">`
- Mac 前提の記事は frontmatter の `os` を `mac` にし、記事の先頭に「macOS で確認」と出す。Windows で開いた人のコピー用プロンプトには「Windows に置き換えた手順で」と一文足す

## 技術構成と配信

- **フレームワーク**: Astro 7 の静的出力のまま
- **フロントエンド**: React・Ark UI・Panda CSS・pagefind は外す。CSS は素の 1 ファイルにし、クライアント JS はコピーボタンの数行だけにする
- **Markdown 処理**: TanStack Markdown に移す（試作結果・手当て・アフィリエイトのリンク処理は [ai-native-rebuild.md](./ai-native-rebuild.md#再調査-markdown-の処理を-tanstack-markdown-に移す) を流用）
- **配信**: Cloudflare Workers の静的アセット（wrangler）。Cloudflare Pages からの切り替えは本人が行う

## 記事の frontmatter の型

`blogs/` とリポジトリの記事で共通して使う frontmatter の仕様。既存記事の `author`・`icon` はブログ特化に伴い不要とする。

| 項目 | 型 | 必須 | 形式・既定値 | 用途 |
|---|---|---|---|---|
| `id` | `string` | 必須 | `/^[a-zA-Z0-9-]{21}$/`（21 文字） | 記事の一意識別子 |
| `title` | `string` | 必須 | — | 記事タイトル |
| `slug` | `string` | 必須 | `/^[a-z0-9-]+$/` | URL の `/posts/<slug>` に使う |
| `description` | `string` | 必須 | — | 要約・`og:description`・`/llms.txt` |
| `tags` | `string[]` | 任意 | 既定 `[]` | タグ一覧 |
| `createdAt` | `string` | 必須 | ISO 8601（`+09:00` 付き） | 公開日時 |
| `updatedAt` | `string` | 必須 | ISO 8601（`+09:00` 付き） | 更新日時 |
| `status` | `'draft' \| 'publish'` | 必須 | 既定 `'draft'` | 公開状態。`publish` のみ同期対象 |
| `os` | `'mac' \| 'windows' \| 'any'` | 任意 | 既定 `'any'` | 確認済み OS。`mac` 時に注記とプロンプト差分を出す |
| `pr` | `boolean` | 任意 | 既定 `false` | 広告（アフィリエイトリンク）を含むか |

`createdAt`・`updatedAt` は `2026-12-06T12:00+09:00` のように `+09:00` を必須とし、タイムゾーンの無い日付はスキーマで弾く。

`src/content.config.ts` の Zod スキーマ定義の目安:

```ts
const jstDateString = z
  .string()
  .regex(/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(:\d{2})?\+09:00$/)
  .transform((date) => new Date(date));

const postSchema = z.object({
  id: z.string().regex(/^[a-zA-Z0-9-]{21}$/),
  title: z.string(),
  slug: z.string().regex(/^[a-z0-9-]+$/),
  description: z.string(),
  tags: z.array(z.string()).default([]),
  createdAt: jstDateString,
  updatedAt: jstDateString,
  status: z.enum(["draft", "publish"]).default("draft"),
  os: z.enum(["mac", "windows", "any"]).default("any"),
  pr: z.boolean().default(false),
});
```

## 実装の順番

1. [NAS-302](https://linear.app/nasubi/issue/NAS-302): vault に `blogs/` を作り、記事 6 本を移す
2. [NAS-303](https://linear.app/nasubi/issue/NAS-303): 記事ビューワーに削る（Astro 7・about と products を外す）
3. [NAS-304](https://linear.app/nasubi/issue/NAS-304): Markdown を TanStack Markdown に移す
4. [NAS-307](https://linear.app/nasubi/issue/NAS-307): vault の `blogs/` から記事を取り込む同期スクリプト
5. [NAS-308](https://linear.app/nasubi/issue/NAS-308): AI に渡しやすい出し方（`.md`・`llms.txt`・コピーボタン・OS の差）
6. [NAS-305](https://linear.app/nasubi/issue/NAS-305): Cloudflare Workers で配る設定
7. [NAS-309](https://linear.app/nasubi/issue/NAS-309)（本人）: `nasubi.dev` を Workers に切り替え、Pages を止める
8. [NAS-306](https://linear.app/nasubi/issue/NAS-306): hime の下書きの保存先を `blogs/` に変える
9. [NAS-310](https://linear.app/nasubi/issue/NAS-310): デザインを当てる（[NAS-265](https://linear.app/nasubi/issue/NAS-265) のあと）、[NAS-311](https://linear.app/nasubi/issue/NAS-311): OGP を PNG で作る
