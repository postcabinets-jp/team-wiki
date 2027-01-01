<p align="center"><img src="docs/cover.png" alt="Team Wiki: Write, search, and version internal docs." width="100%"></p>

# Team Wiki

**Write, search, and version internal docs.** Open-source, self-hosted alternative to Notion.

社内の文書を書き、探し、前の版にも戻せるWikiです。Notionの代わりに、自分の環境で動かせるオープンソースです。

[![CI](https://github.com/postcabinets-jp/team-wiki/actions/workflows/ci.yml/badge.svg)](https://github.com/postcabinets-jp/team-wiki/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-111111)](LICENSE)
![TypeScript](https://img.shields.io/badge/TypeScript-111111?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-111111?logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-111111?logo=supabase&logoColor=white)

[English](#english) · [日本語](#日本語)

## English

> **Early stage.** This app has not had a security review. Try it, fork it, and build on it, but don't store real customer data in it yet.

### What it does

- **Block editor** — write pages with headings, lists, task lists, quotes and code blocks, saved automatically
- **Version history** — keeps the last 50 versions of each page and restores any of them
- **Search** — find pages by title and body text using PostgreSQL full-text search
- **Page comments** — comment on a page and mark threads resolved
- **Workspaces** — create separate workspaces, each with its own pages and settings
- **Sign-in** — email and password or Google, with password reset

### Not built yet

- **Databases (table, board, calendar, gallery)** — view code exists, but no screen creates a database
- **AI assistant** — the API key can be saved, but nothing calls an AI model
- **Public page sharing** — the publish toggle never sets the public slug, so there is no public URL
- **Member invitations** — the required get_user_id_by_email database function is not in the migration
- **Templates** — the sidebar links to a page that does not exist
- **Page and space permissions** — only workspace roles are used; there is no screen for spaces

### Run it locally

You need Node.js 22 and a [Supabase](https://supabase.com) project.

1. Clone and install.

   ```bash
   git clone https://github.com/postcabinets-jp/team-wiki.git
   cd team-wiki
   npm install
   ```

2. Run the migration in the Supabase SQL editor.

   - `supabase/migrations/001_initial_schema.sql`

3. Create `.env.local`.

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

   # optional / 任意
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   ```

4. Start the app and open http://localhost:3000.

   ```bash
   npm run dev
   ```

To use Google sign-in, enable the Google provider in Supabase Auth and add your redirect URLs.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fpostcabinets-jp%2Fteam-wiki&env=NEXT_PUBLIC_SUPABASE_URL,NEXT_PUBLIC_SUPABASE_ANON_KEY&project-name=team-wiki)

### Stack and tests

Next.js 16 · React 19 · TypeScript 5 · Supabase · Tiptap 3 · Tailwind CSS 4 · shadcn/ui · Zod 4 · Vitest 4

`npm test` runs unit tests for input validation. There are no end-to-end tests yet.

## 日本語

> **開発の初期段階です。** セキュリティの専門的な確認は受けていません。試用や改造は自由ですが、実際の顧客データはまだ入れないでください。

### できること

- **ブロックエディタ**: 見出し、箇条書き、タスク、引用、コードを書けて自動保存
- **版の履歴**: ページごとに50件まで残し、元に戻せる
- **全文検索**: PostgreSQLでタイトルと本文を検索
- **ページコメント**: コメントを書き、解決済みにする
- **ワークスペース**: 組織ごとにページと設定を分けて作る
- **ログイン**: メールとパスワード、またはGoogle。再設定あり

### まだできないこと

- **データベース表示**: 表示はあるが作成する画面がない
- **AIアシスタント**: キーは保存できるがAIを呼ぶ処理がない
- **公開ページ**: 公開の切替で公開用の文字列が作られずURLがない
- **メンバー招待**: 必要なDB関数がマイグレーションにない
- **テンプレート**: サイドバーのリンク先がない
- **ページ・スペース単位の権限**: ワークスペースの役割だけで、スペース管理画面はない

### 手元で動かす

Node.js 22と[Supabase](https://supabase.com)のプロジェクトが必要です。

1. コードを取得して、必要なパッケージを入れます。

   ```bash
   git clone https://github.com/postcabinets-jp/team-wiki.git
   cd team-wiki
   npm install
   ```

2. SupabaseのSQLエディタで、次のファイルを実行します。

   - `supabase/migrations/001_initial_schema.sql`

3. 上の英語の手順3と同じ内容で`.env.local`を作ります。

4. `npm run dev`で起動し、http://localhost:3000 を開きます。

Googleログインを使うときは、Supabase AuthでGoogleを有効にし、戻り先のURLを登録します。

`npm test`で入力チェックの単体テストが動きます。画面を通したテストはまだありません。

## License

[MIT](LICENSE)

---

Built by [POSTCABINETS](https://post-cabinets.com) in Osaka, Japan. More projects: [github.com/postcabinets-jp](https://github.com/postcabinets-jp)
