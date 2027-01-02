# Yokohama Funnies - 横浜ファニーズ 公式サイト

草野球チーム「横浜ファニーズ」の公式Webアプリケーション。試合結果・予定管理、選手名簿、試合別の打撃・投手成績、出欠管理、オーダー表（打順表）、写真ギャラリーなどを、5段階の権限制御のもとで運用しています。minami-baseball-ob（横浜市立南高校 野球部OB会サイト）を template として 2026-05-10 から構築。

**https://yokohama-funnies.vercel.app/** | ソースコード: private | 公開 cron workflow: [yokohama-funnies-public-cron](https://github.com/yasumorishima/yokohama-funnies-public-cron)

<!-- insights-start (auto-updated daily by GitHub Actions) -->

### どこから見に来ているか

| 直接アクセス | リンク経由 | 検索 | SNS | その他 | スマホから |
|---:|---:|---:|---:|---:|---:|
| 53% | 45% | 2% | 0% | 0% | 68% |

<sub>直近30日の割合。参照元は訪問（セッション）ごと、スマホは閲覧ごとに数えています。</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="insights/channels-dark.svg"><img src="insights/channels-light.svg" alt="直近30日の参照元の割合" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="insights/channels-monthly-dark.svg"><img src="insights/channels-monthly-light.svg" alt="月別の参照元の割合" width="100%"></picture>

<sub>最終更新 2027-01-02（JST）・Google Analytics 4 の集計（サイトの [アクセス解析ページ](https://yokohama-funnies.vercel.app/insights) と同じデータの参照元を 5 つにまとめたもの）を GitHub Actions が毎日取得。</sub>

<!-- insights-end -->

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | **Next.js <!--stat:next-->16<!--/stat-->** (App Router / React <!--stat:react-->19<!--/stat--> / Server Components) |
| Language | **TypeScript <!--stat:typescript-->5.9<!--/stat-->** (strict mode) |
| Styling | **Tailwind CSS <!--stat:tailwind-->4<!--/stat-->** (PostCSS-first, `@theme` CSS variables) |
| Database | **Supabase** (PostgreSQL + RLS + DB Triggers, Tokyo region / Free plan) |
| Auth | **Supabase Auth** (Google OAuth / SSR cookie pattern)。ログイン失敗時は生の技術エラー（PKCE 等）を表示せずやさしい日本語に変換し、PKCE/verifier 系は1回だけ自動リトライ（ループ防止）で多くは無音でログイン完了。ログイン方法は Google だけで、Supabase 側のメール＋パスワードのログインは無効（2027-01-01） |
| Storage | **Supabase Storage** (photos + scorebook images, client-side resize) |
| Hosting | **Vercel** (Hobby plan, git push auto-deploy) |
| CI/CD | **GitHub Actions** (会員申請 / role sync / monitoring は public repo [yokohama-funnies-public-cron](https://github.com/yasumorishima/yokohama-funnies-public-cron) で実行 — private repo の GHA quota 枯渇対策、GitHub App installation token で private repo に push/PR back) |
| Analytics | **Google Analytics 4** (`G-PJQFLXL3P6`)。オプトアウト方式（既定で計測 ON・同意ポップアップなし、プライバシー / 設定の「計測を止める」トグルで停止可）。**公開ダッシュボード `/insights`**（GA4 Data API・日別 PV / 人気ページ〔試合詳細は実名解決〕/ 参照元 / 端末を inline SVG 表示、ISR 1h、cookieless） |
| Weather | **Open-Meteo API** (free, no API key, 30-min ISR cache + external cron warm) |
| Testing | **Playwright** (e2e: skeleton / navigation / weather / screenshot) |
| GitHub integration | **GitHub App `yokohama-funnies-bot`** (Installation token via `@octokit/auth-app`, PAT-less) |
| External | **Google Apps Script** (Member form dispatch + feedback Gmail notification + hourly heartbeat) |

---

## Architecture

```
                         +-----------------+
                         |   Google Form   |
                         |   (Member)      |
                         +--------+--------+
                                  |
                         Google Apps Script
                                  | HMAC (WEBHOOK_SECRET)
                                  v
                         +-----------------+
                         |  Vercel API     |
                         |  /api/gas-proxy |  (GitHub App yokohama-funnies-bot)
                         +--------+--------+
                                  | repository_dispatch (target: yokohama-funnies-public-cron)
                                  v
     +----------------------------+----------------------------+
     |     GitHub Actions (yokohama-funnies-public-cron, public)|
     |  member-request  sync-roles  health-check (hourly)      |
     +---+---------------------+-------------------------------+
         | App token push      | App token + Supabase REST
         | + PR back to        | + GAS approval-notify
         | private repo        |
     +---v---------------------v---+     +-------------------+
     |         GitHub Repo         |     |   Vercel (CDN)    |
     |  config/members.yml (RBAC)  +---->+   Auto Deploy     |
     |                             |push |                   |
     +-----------------------------+     +--------+----------+
                                                  |
                                         +--------v----------+
                                         |   Next.js App     |
                                         +--------+----------+
                                                  |
                               +------------------+------------------+
                               |                  |                  |
                      +--------v---+    +---------v----+   +---------v---+
                      | Supabase   |    | Supabase     |   | Supabase      |
                      | PostgreSQL |    | Auth (OAuth)  |   | Storage       |
                      | + RLS/Trig |    | Google SSO   |   | photos/       |
                      |            |    | 5-tier RBAC  |   | scorebooks/   |
                      +------------+    +--------------+   +---------------+
```

---

## Project Scale

<!-- stats-start (auto-updated by GitHub Actions) -->
| Metric | Count |
|--------|-------|
| TypeScript/TSX files | <!--stat:ts_files-->191<!--/stat--> |
| Lines of code | <!--stat:loc-->~28200<!--/stat--> |
| Page routes | <!--stat:pages-->55<!--/stat--> |
| API routes | <!--stat:apis-->11<!--/stat--> |
| Reusable components | <!--stat:components-->68<!--/stat--> |
| DB tables (+ history) | <!--stat:tables_main-->35<!--/stat--> + <!--stat:tables_hist-->6<!--/stat--> |
| DB migrations | <!--stat:migrations-->88<!--/stat--> |
| GitHub Actions workflows | <!--stat:workflows-->2<!--/stat--> |
| e2e tests | 18 |
| Hosting cost | ¥0 / month |
<!-- stats-end -->

---

## Key Features

### 5-Tier Role-Based Access Control

Proxy + RLS の2層で認可を実施。全操作を権限に応じて制御。

| Level | Role | Access |
|-------|------|--------|
| 1 | Guest | Public pages |
| 2 | `viewer` | Logged in, awaiting approval |
| 3 | `member` | + Member-only pages (選手成績 / 出欠 / オーダー表 / 会員専用投稿 / スコアブック閲覧) + 予定（試合・練習・懇親会） |
| 4 | `editor` | + Content CRUD (10 edit pages + inline editing) + 会計 |
| 5 | `admin` | + User management, audit logs, trash |

- **Next.js Proxy** (`proxy.ts`): Route-level access control, redirect unauthorized users
- **Supabase RLS**: Row-level policies using `get_user_role()` DB function
- **Component-level**: `useAuth()` hook for conditional UI rendering
- New OAuth signups auto-receive `viewer` via an `auth.users` trigger

### Automated Member Management Pipeline (PR-based)

Google Forms から PR 作成、マージで権限反映まで、**個人情報をGitに一切残さず**に完結する会員管理フロー。minami-baseball-ob と同一 topology。

```
Google Form submit (氏名 + 背番号)
  -> Google Apps Script gas-member-form (HMAC-signed call to Vercel proxy)
    -> Vercel /api/gas-proxy/dispatch (GitHub App yokohama-funnies-bot via Installation token)
      -> GitHub repository_dispatch (target: yokohama-funnies-public-cron)
        -> GitHub Actions member-request.yml: auto-create PR editing config/members.yml
        -> GAS notifyAdmin: Gmail notification to admin
          -> Admin merges PR
            -> GitHub Actions sync-roles.yml (*/5 polling): config/members.yml + config/members/*.yml -> Supabase user_roles
            -> GAS approval-notify: approval email to the applicant
```

- 会員承認 = 管理者が PR をマージするだけ（viewer→member 昇格は冪等同期）
- 編集権限が必要な人は admin が `config/members.yml` の `editor:` に移してマージ（編集権限の要不要は申請者に聞かない方針）
- funnies private repo は GHA quota 枯渇のため、Actions は public repo `yokohama-funnies-public-cron` で実行

### In-App Feedback Form

メンバーが GitHub アカウント不要でフィードバックを送信できる仕組み。サイト内 `/feedback` ページで完結。

```
/feedback page (Google login required)
  -> Next.js API route /api/feedback
    -> GitHub App yokohama-funnies-bot: create GitHub Issue on private repo
    -> GAS Web App doPost (FEEDBACK_GAS_URL): Gmail notification to admin
```

- Google login required (Supabase Auth)
- Issue auto-created on the private repo so the team can triage on GitHub

### Per-Game Stats & Scorebook Images

紙のスコアブックを起点に、試合別の打撃・投手成績を DB 化して集計表示する仕組み。

- **Per-game batting / pitching tables**: `game_player_batting`（1 試合 1 選手 = 1 row、PA/AB/H/2B/3B/HR/RBI/BB+HB/犠/盗/三振）と `game_player_pitching`（IP/R/H/K/BB/W/L）が `/members-only/stats` の primary source。試合別に分解できない年度は `season_aggregates_batting` / `season_aggregates_pitching`（`season_year` + `player_id` 単位のシーズン通算）で補完（2024 シーズン = 打撃 19 名 + 投手 7 名）
- **打順・登板順**（2026-10-18）: `game_player_batting.batting_order`（打順の枠・空欄＝不明）/ `batting_sub`（同じ枠の出場順・0＝先発）と `game_player_pitching.pitching_order`（登板順・1＝先発）。試合結果ページの試合別成績は左端に打順（枠の先頭の人だけ数字）を出して打順順に並べ、投手は登板順。順番が未入力の行は背番号順で末尾（`lib/stats-order.ts`）。編集フォームに 打順 / 交代 / 登板 の入力欄（範囲・重複チェックつき）
- **守備位置**（2026-11-08）: `game_player_batting.position`（投 捕 一 二 三 遊 左 中 右 指・途中で変わったら「捕→投」・空欄＝記録なし）。試合結果ページの試合別成績に「守備」欄（記録のある試合だけ）、編集フォームに入力欄。既存の試合はスコアブックの「シート」欄から入れた
- **通算・シーズン集計**: 試合ごとの成績と、試合ごとの記録が無い年のシーズン集計をアプリ側で足す（会員の選手成績ページ・選手ページ・チーム成績で共通）。未公開シーズンは admin 以外の集計に入れない。率は分母ゼロなら —（打席に立っていない人の打率を .000 と出さない）、失点率と K/7 は 1 試合 7 回で換算
- **Editor 手入力 UI** `/edit/game-stats` (hub) + `/edit/game-stats/[result_id]`: 上半分にスコアブック画像、下半分に打撃 / 投手タブ + 選手 picker + inline input + bulk UPSERT。mobile (≤640px) は 1 選手 = 1 card。data 整合性 guard（`2B+3B+HR > H` や `AB > PA` を throw）
- **Scorebook viewer**: private bucket `scorebooks/<game_date>/*` convention、admin client で list + 1h signed URL、member+ は試合詳細 `/results/[id]` で画像を inline 閲覧。editor は同 page で 90°/180° step 回転（sharp 経由 API `/api/scorebooks/rotate`）+ client upload UI（multi file / 10MB 上限）
- **Auto-rotate on upload**: editor がアップした画像は Storage 直アップ後に `/api/scorebooks/normalize`（sharp）が EXIF 正規化＋縦向きなら 90° 回転で横向き（既存の 3300×2550 に統一）へ自動整正。既に横向きなら skip。撮影向きに依存せず常に横向きで保存される（手動回転は override として存置）
- **Scorebook ingestion**: companion repo `baseball-scorebook-ocr`（private R&D）+ 既存スプレッドシートからの移行
- **Stats page** `/members-only/stats`: 打撃 / 投手タブ + 年度フィルタ（全年 / 2026 / 2025 / 2024）+ 大会フィルタ（全部 / ワイワイリーグ / 区民大会 / 練習試合。年度と掛け合わせ。大会の分からない 2024 のシーズン集計は大会で絞ると入らない）+ sortable headers。打撃は全選手表示（0 打席含む、休部は grayed-out）、投手は登板選手のみ。シーズンは試合ごとの `results.season`（空欄なら試合日の年）。**規定打席（チーム試合数×1）到達者の打率・OPS（投手は失点率・WHIP）をアクセント色で強調**。打撃・投手それぞれに切り替えスイッチ 2 つ（2026-11-15・どちらも既定オフ・掛け合わせ可・オンで表示人数を出す）: 「規定打席／規定投球回 到達者だけ」と「50歳以上だけ」。50 歳以上は**各年の成績をその年の 12/31 時点の年齢で数え**、全年は 50 歳以上だった年の分だけを合計（年末の 50 歳以上の部の表彰用）。生年月日は誰も直接読めない表 `player_birthdates` に幅（正確な日か学年の範囲）で置き、会員の画面には所有者権限の関数 `players_age_50_plus(年度)` が返す選手 id だけを渡す（生年月日そのものは画面・通信に出ない・範囲の遅いほうで判定・年度は 2000〜来年に限る・未ログインは実行不可）。規定の基準は絞る前の全選手から数える。打撃タブの上に OPS（出塁率＋長打率）、投手タブの上に WHIP（（被安打＋与四死球）÷投球回）の式・意味・例を書いた説明を出す（草野球の指標に慣れていない人向け・既定は折りたたみ・用語集へのリンク付き）。成績用語集 `/glossary` は会員以外も見られ（データを読まない静的ページ）、フッターからたどれる。試合別データの無い年度（2024）は `season_aggregates_*` の通算値を per-game の年度とシームレスに合算

### Roster & Public ROSTER Section

- **Player roster** `/members-only/players`: 背番号 / ポジション / 打投左右 / status / team_role / 写真 + コメント
- **Guest players** (`players.is_guest`): 名簿 form の「助っ人」 checkbox、ON で `jersey_number=NULL` 強制、`/stats` 累計から除外、名簿末尾 group
- **Public roster（選手一覧）**: home top の公開 section。`players_public` view（anon-readable、sensitive 列除外 + active + 非削除 + 助っ人除外）経由で写真 + 背番号 + 役職 + 名前 + ポジション + コメントを grid card 表示。最初は折りたたみ（「選手 N 人を見る」で開く。「チームメンバーはこちら」から来たときは自動で開く）
- **対外名 (public_name)**: 選手ごとに公開ページ専用の表示名を設定可能。`players_public` view が `COALESCE(NULLIF(public_name,''), name)` で解決し、設定があれば公開ロスターはその名前、空欄なら本名を表示。会員向けページ（選手名簿 / 成績 / box score）は常に本名

### Attendance Management

- 出欠回答ページ + 試合詳細ページ内の出欠 toggle（○/△/×、member 以上、集計と名簿表示）
- **△（未定）は「いつ決まるか（回答予定日）」とコメントが必須**（2026-11-15）: 集計する人が目処を立てられるように。画面では日付とコメントを入れて「決定」で保存、DB でも `attendances.decide_by` と CHECK 制約（`NOT VALID`＝以後の書き込みだけを検査）で強制。全員の回答一覧に「M/D(曜) までに回答」を表示
- **回答は承認済み会員（member 以上）のみ**: RLS `attendances_insert_self` / `attendances_update_self` が `(auth.uid() = user_id AND is_member_or_above()) OR is_editor_or_above()`。新規 Google ログインは `viewer`（承認待ち）で入るため、承認前は回答 UI を出さず「会員として承認されると回答できます」を表示。editor / admin は代理入力のため無条件。閲覧側 `attendances_read` も member 以上
- **2026-09-01 (JST) から本格運用（自動切替）**: 基準日は `lib/utils.ts` の `ATTENDANCE_CUTOVER_JST` 1 箇所。①試合詳細の「出欠はサークルスクエアが本番です」案内は**試合日基準**（`isCircleSquarePrimaryFor(game_date)`）で、9 月以降の試合には最初から出さない ②出欠一覧の併用案内は一覧に 8 月までの試合が残っている間だけ表示 ③予定ページの「本格運用前（仮表示）」バッジは今日基準で 9/1 に消える。未ログイン時は「ログインして回答」ボタン（`/login?redirect=...`）
- `attendances` table は `schedule_id + user_id` UNIQUE、集計 view `attendances_with_user`

### Lineup / オーダー表 (打順表)

- 試合詳細ページ内で editor 以上が**打順（守備位置つき）+ 控え + 助っ人**のオーダー表を作成・共有（試合ごと 1 枚、`lineups` の `schedule_id` UNIQUE、`starters` / `bench` は JSONB）
- 打順は可変枠（既定 9、追加 / 削除 / 並べ替え）+ 守備位置（投捕一二三遊左中右指）。控えは別枠。**助っ人は名簿外でも自由入力**（名前 + 背番号を保持）。選手選択は当該試合の**出欠 ○ 回答者を先頭表示**
- **下書き / 公開トグル**（`is_published`）で試合直前まで準備 → 会員に共有。下書きは RLS で会員から不可視
- **共有ボタン**で打順をプレーンテキスト化し `navigator.share`（モバイルは LINE 等の共有シート）で共有
- **公開すると home「新着情報」に teaser 表示**（`⚾ オーダー表: vs ○○戦`、クリックで試合詳細へ）。`lineup_news` view 経由で非機密列のみ anon 公開、打順の中身は member ゲートのまま。監督メッセージと同型

### Survey (アンケート)

- 会員アンケート機能。`/members-only/surveys` 一覧 + 詳細で member 以上が回答、editor 以上が `/edit/surveys` で作成 / 編集 / 論理削除
- **単一 / 複数選択**両対応 + コメント欄（任意）、回答期間（`starts_at` / `ends_at`、JST）、回答者名の公開 / 回答内容の公開 / 回答変更可否を**アンケートごとにトグル**設定
- 回答は本人 1 行（`survey_responses` の `survey_id + user_id` UNIQUE）、選択肢は `survey_response_options` で複数保持。集計（選択肢ごとの件数 / %）と回答一覧を表示
- **非公開トグルは RLS で強制**: `responses_public=false` の他人回答は read 不可、`names_public=false` は集計 view が氏名 / 背番号を NULL 化（editor 以上は常に閲覧可）

### Content Management (Custom CMS)

外部CMSを使わず、**Supabase + Next.js で構築した独自CMS**。ソフトデリート、変更履歴、監査ログを標準装備。

- **10 editor pages** (3 groups: 試合関連 / チーム情報 / その他): Results, Schedule, Announcements, Survey, Media, Game Stats, Manager Comment, Team Message, Kaikei (会計), Account
- **Inline editing**: Edit content directly on detail pages (no page transition)
- **Update tracking**: All tables have `updated_by` (auto-set by DB trigger via `auth.uid()`)
- **Soft delete + 7-day trash**: Auto-purge via scheduled GitHub Actions
- **Change history**: DB triggers auto-save previous versions on UPDATE/DELETE
- **Audit logs**: All privilege changes and deletions are recorded
- **Bidirectional linking**: Schedule <-> Results linked by `schedule_id`, photos shared across both (`photos.schedule_id` ties photos to result-less events such as 練習 / 飲み会)
- **Manager comment**: `/results/[id]` 試合詳細に member 限定で監督コメント本文を inline 表示、editor のみ投稿 / 編集、1 試合 1 件、履歴 trigger 付き
- **Members-only posts** (`members_posts`): 2 categories — 会計記録 / 連絡事項（会員専用ページのカードは会計記録だけ。連絡事項とアンケートは使っていないのでカードを出していない＝URL では開ける）。「会計記録」の上には会員向けに年度ごとの収支報告書（費目ごとの合計だけ）と予算案が出て、editor には入力ページへのボタンも出る
- **Team message** `/edit/team-message`: editor 以上、home top に DB-backed 表示、履歴保持
- **Kaikei (会計)** `/edit/kaikei` (2026-12-18): 横 1〜12 月 × 縦 メンバー＋「チーム全体」の入力表に費目ごとの金額を入れ、`/edit/kaikei/report` で年末の収支報告書（借方＝前期より繰越＋収入／貸方＝支出＋次期繰越・摘要は件数から自動・A4 横で印刷）を組む。費目は画面から追加・非表示、同じ金額を複数人に入れる「まとめて入力」付き。editor 以上だけが読み書き（anon は GRANT なし・物理削除なし・変更履歴つき）。日々の入力は 2027 年度からで、それより前の年度は紙の収支報告書の金額を入れて同じ画面で見られる（内訳の無い年は 12 月・チーム全体にまとめる）。入出金は PostgREST の 1000 行の上限で黙って切れないよう 1000 行ずつ区切って全件読み、途中で失敗したら集計しない。`/edit/kaikei/budget` で年度ごとの予算案（紙と同じ 借方／貸方 の形・科目は費目と結び付けず紙のとおりに 1 行ずつ・注記つき・前年度の予算案を写して直せる・A4 横で印刷）も入力でき、会員は「会計記録」で収支報告書と予算案を年度ごとに見られる。会員は費目と年度だけ読め、入出金は SECURITY DEFINER の関数 `kaikei_report_lines()`（年度・費目・金額ごとの件数だけ・選手は返さない）から報告書を組む＝誰がいくら払ったかは会員に見えない。入力表は空のマスに「＋」が出て、マスを押すと表の下のその月の入力欄まで画面が動く。パンくずは「トップ / 会員専用 / 会計記録 / 収支の入力」（2026-12-19）。前の年度の入出金をあとから直して、次の年度の「前期より繰越」と合わなくなったときは、入力画面に知らせとボタンが出て、その場で直せる。表に無い人（助っ人・休部）は、表の下の「＋ 表に無い人」から足せる（2026-12-24）。
- **Bylaws (規約)** `/members-only/kiyaku` (2026-12-20): チームの規約と別添4（個人成績規定＝表彰の基準）の写真を出す（会員専用ページから）。写真は非公開の bucket `members-docs` の `kiyaku/` に置き、名前順に並べる（会員以上が読める・押すと大きく開く）。差し替え・追加は `kiyaku/` に写真を置くだけ
- **Team duties (役割分担)** `/members-only/duties` (2026-12-20): 誰が何の担当か（代表・会計・グランド抽選・用具など）を年度ごとに出す（会員専用ページから）。「担当ごと」の一覧と「表（紙と同じ形）」を切り替え、表は editor 以上が「表を編集する」→マスを押すたびに ○ → △ → 空 と変わってそのまま保存。表 `team_duties`（年度・区分 運営/試合・担当名・並び）と `team_duty_assignments`（担当×選手 1 マス 1 行・印 ○/△/空）、読めるのは会員以上・書けるのは editor 以上・anon は何もできない（`20261220c_team_duties.sql`）。担当と人の対応は氏名と結び付くので repo に置かず DB にだけ入れる。紙の写真は非公開の bucket `members-docs` の `duties/<年度>-NN.jpg` に置くと、その年度のページの下に出る（会員以上が読める）
- **Parking claims (駐車場代)** `/members-only/parking` (2026-12-19): 会員が車を出して払った駐車場代を、日付・金額・**レシート（写真か PDF・必須）**を付けて自分で入れる（3 本線のメニューと会員専用ページから）。入れた分はそのまま会計の入力表のその人の行・その月に入って集計にも入り、editor 以上が「承認」を押すまで「確認要」と出る（入力表の上に確認要の一覧）。費目の印 `kaikei_items.needs_receipt` が付いた費目（駐車場代）だけが対象で、日付とレシートが必須（DB のトリガーでも断る・日付と年度・月の一致も見る）。会員が読める・入れられるのは自分の選手の行のその費目だけ、できる変更は承認前の取り消しだけ。レシートは非公開の bucket `kaikei-receipts`（`<uid>/…`・本人と editor 以上だけ読める・上書き・削除のポリシーなし）。写真は長辺 1600px の JPEG に縮めてから送る。**返金**（2026-12-20）: 入出金の `refunded_at`／`refunded_by`（空＝返金待ち）。入力表の上の「🚗 駐車場代の返金待ち」に承認済みでまだ返していない分が人ごと・年度をまたいで出て、お金を返したら「返金した」で返金済みにする（間違えたら「返金待ちに戻す」）。本人のページにも「返金待ち」「返金済み」と返金待ちの合計が出る。承認前の分は返金済みにできず、会員は変えられない（DB のトリガー）。紙の記録から SQL で直接入れる過去分だけは日付・レシートなしで入れられる。2026 年度の駐車場代は会計担当の連絡どおり 1 人ずつに分けてある（合計は報告書と同じ・紙から入れた分のメモが全部同じならそれを摘要に出す）

### Game Type Taxonomy (草野球向け)

- **Results**: 公式戦 ワイワイリーグ / 公式戦 区民大会 / 練習試合 / その他
- **Schedule**: 上記 + 練習 / 飲み会・懇親会
- **予定は会員以上だけ**（2026-11-10）: 会員以外の人（未ログイン・承認待ち）に見せるのは新着情報（お知らせ・試合結果）・試合結果・戦績・ギャラリーまで。RLS `schedule_read` と予定を読む 3 つの view を `is_member_or_above()` で絞り、予定の一覧・詳細（`/schedule/*`）はほかの会員ページと同じく、未ログインをログイン画面へ、承認待ちをアクセス拒否の画面へ送る（noindex・サイトマップからも外す）。予定に紐付く写真は、取り消していない・懇親会でない予定のものだけ誰でも見られる（所有者権限の関数 `schedule_photo_visible` で予定の種別だけを判定）
- **Result filter** (`/results`): すべて / ワイワイ / 区民大会 / 練習試合 / その他
- 試合結果ページに「🏆 区民大会公式 試合結果ページ（横浜南区野球協会）↗」 外部リンク
- **中止は赤い打消し線 + 赤字「中止」**: `schedule.status = '中止'` / `results.result = '中止'` の行は題名（vs 相手 / 種別）に赤い打消し線を引き、直後に赤字で「中止」を添える（予定一覧 / 予定詳細 / 出欠一覧 / 戦績一覧 / 戦績詳細 / home の戦績カード）。home の月カレンダーはセル幅が狭く文字を足すと相手名が切れるため、チップ自体を赤系に変える。右上の「中止」バッジは併置のまま残し、色以外の手がかりも確保。中止は戦績集計から除外

### イニング別スコアボード (Line Score)

イニングデータを入力した試合は、試合結果一覧 (`/results`) と試合詳細 (`/results/[id]`) で野球中継風のラインスコア (各回得点 + R 合計) を表示。

- 先攻チームを上段 / 後攻チームを下段に配置 (`results.inning_scores` JSONB: `{ is_home, us[], them[] }`)
- 後攻のサヨナラ勝ち・最終回を攻撃しなかった場合 (×) は `x` 表記を自動判定
- 編集フォームから先攻/後攻 + 各回得点をカンマ区切りで入力。未入力の試合は従来どおり合計点 + 勝敗バッジのみ
- チーム名と R (合計) 列は横スクロール時も sticky 固定、モバイル幅でも判読可能

### 会場地図 (Venue Map)

試合詳細 (`/schedule/[id]`) に会場の地図を表示。会場名から Google Maps Embed で地図を描画し、Google Maps / Apple Maps の経路リンクを併設。

- 会場名で地図をセンタリング、ワンタップで経路案内を起動 (モバイルは各アプリで開く)
- 地図キー未設定の環境では地図を省略し、経路リンクのみを表示（機能は劣化せず動作）
- **グラウンドの広さ（推定）**: 天気・試合詳細・試合結果の地図の下に、球場の左翼・中堅・右翼までの距離を、航空写真（国土交通省 Project PLATEAU・国土地理院）に線を引いて見せる。本塁が下・中堅が上になるよう回し、どの球場も同じ縮尺。測った値は「約◯m」、公表値が見つかった球場には出典つきで並べる（推定との差は 3m 以内）。保土ヶ谷公園の軟式野球場は A 面・B 面を別々に出し、外野がつながっていて途中にフェンスが無いので、中堅・左中間・右中間は向こう側のフェンスまで測る。測れない会場は何も出さない。公開ページ `/ballparks`「野球場一覧」でチームが使う 10 か所・11 面を見くらべられる。一覧に無い球場も、測ってあれば予定・試合結果に入れたときに図が出る

### Weather Forecast Integration

Open-Meteo API（無料）を使った球場別天気予報。予定との連動で試合当日の天気をすぐ確認できる。

- **`/weather` page**: 横浜スタジアムを先頭（デフォルト展開）に、チームが使う 10 か所だけを並べる。expandable cards with 3-day forecast + hourly breakdown
- **Schedule integration**: 試合当日の天気を試合詳細・home top カードに表示
- **降水量 (mm)**: 日別カードに「累計 N.Nmm」、時間帯別に毎時 mm 値で常時表示
- **雨アイコン 4 段階**: mm 値で 小雨 / 中雨 / 大雨 / 暴風雨 に分割（daily 5/30/80 mm + hourly 1/5/15 mm 閾値）、確率同値でも強度差が視覚的に分かる
- **雪は雪だるま・みぞれは雪だるま＋雨粒**（2026-12-20）: 雪の「雲＋短い線」は小さいと雨と見分けにくかったので雪だるまの絵に変更。Open-Meteo には「みぞれ」の天気コードが無いため、同じ 1 時間に雨（`rain`+`showers`）と雪（`snowfall`）が両方 > 0 なら WMO の「雨と雪」68（弱）/69（強）に置き換え、ラベル「みぞれ」。日の表示は混じる時間がある日だけ（朝雨・夜雪は除く）。着氷性の雨（56-57/66-67）も同じ絵。弱いみぞれは雨と同じく降水確率 20% 未満なら傘を出さない
- **WBGT (熱中症指数) warning**: `0.725*T + 0.0368*RH + 0.00364*T*RH - 4.25` で算出、日本スポーツ協会基準で 注意/警戒/厳重警戒/危険 を判定。**判定は current 値ではなく当日 hourly の WBGT ピーク**を使い、朝の時点で午後ピークが来る日も確実に警戒として可視化
- **Open-Meteo API** (free, no key, `wind_speed_unit=ms`, `relative_humidity_2m`), 30-min ISR cache

### Silent-Fail Monitoring

会員申請 / フィードバックの通知経路が静かに止まる事故を防ぐための毎時監視。minami の 1 ヶ月 silent fail 事案の再演防止。

- `yokohama-funnies-public-cron` の `health-check.yml` が毎時 probe を実行: Vercel proxy dispatch / health-check-ack freshness / GAS gas-heartbeat freshness / feedback Web App secret-match
- `check-pipeline-health.py` が member-request / sync-roles の **ワークフロー実行失敗** と sync-roles の **liveness（cron 停止＝6h 以上未実行、GitHub の scheduled cron 間引き ~4h を考慮）** を検出し、異常時は private repo に GitHub issue 自動作成 + GAS Gmail 通知、復旧で自動 close（2026-05-26 追加、minami と監視パリティ）
- GAS `hourlyHealthCheck` time trigger が毎時 heartbeat 送信
- 異常時に admin へ Gmail 警告

---

## Database Design

26 main/utility tables + 5 history tables + views, all protected by Row-Level Security.

```
user_roles ----< results         (author)
    |      ----< schedule        (author)
    |      ----< announcements   (author)
    |      ----< members_posts   (author, member+ read, editor+ write)
    |      ----< bookmarks       (owner, RLS: self-only)
    |
    +-- audit_logs               (auto-recorded by DB triggers)
    +-- *_history (x5)           (auto-saved on UPDATE/DELETE)

players  (背番号 UNIQUE / bats/throws/status / is_guest / photo_path / comment / team_role)
    |  players_public (view: anon-readable roster, sensitive cols filtered)
    +--< game_player_batting     (1 game x 1 player = 1 row, 14 cols)
    +--< game_player_pitching    (1 game x 1 pitcher = 1 row)
    |        lib/career-stats.ts (game_player_* + season_aggregates_*)
    +--< attendances             (○/△/×, schedule_id + user_id UNIQUE)
    at_bats / pitching_logs      (per-PA / per-pitch microdata, reserved)

schedule <---> results           (bidirectional via schedule_id)
photos ----< results | schedule | announcements

Storage buckets:
  photos/        (public, game + player photos, editor+ upload)
  scorebooks/    (private, <YYYY-MM-DD>/*.jpg|png|pdf, editor+ client write, 1h signed URL viewer)
```

### Tables

| Table | Description |
|-------|-------------|
| `user_roles` | Permissions (admin/editor/member/viewer) + display name |
| `players` | Player roster (背番号 UNIQUE, bats/throws/status, is_guest, photo_path, comment, team_role) |
| `game_player_batting` | Per-game batting (1 game x 1 player = 1 row, PA/AB/H/2B/3B/HR/RBI/BB+HB/SF/SB/K) |
| `game_player_pitching` | Per-game pitching (1 game x 1 pitcher = 1 row, IP/R/H/K/BB/W/L) |
| `at_bats` / `pitching_logs` | Per-PA / per-pitch microdata (reserved, currently unused) |
| `attendances` | Attendance (○/△/×, schedule_id + user_id UNIQUE) |
| `lineups` | Batting order sheet (打順表, schedule_id UNIQUE, starters/bench JSONB, draft/publish) |
| `surveys` / `survey_options` | Member surveys + choice options (single/multi, 回答期間, 公開トグル) |
| `survey_responses` / `survey_response_options` | Survey responses (本人 1 行 survey_id + user_id UNIQUE) + selected options (multi) |
| `results` | Game results (ワイワイリーグ / 区民大会 / 練習試合 / その他). Soft delete |
| `schedule` | Events (games, practice, social). Soft delete |
| `announcements` | News posts. Soft delete |
| `kaikei_items` / `kaikei_years` / `kaikei_entries` | 会計: 費目・年度（前期より繰越・注記）・入出金（月・費目・選手 or チーム全体・金額）。editor+ only（会員は費目・年度と関数 `kaikei_report_lines()` の集計だけ）, soft delete, 履歴 `kaikei_entries_history` |
| `kaikei_budget_lines` | 会計の予算案（年度・収入/支出・科目・金額・摘要・並び順）。会員は読める・editor+ が入力, soft delete |
| `members_posts` | Members-only posts (2 categories: 会計記録 / 連絡事項). Soft delete |
| `photos` | Photo metadata (Storage integration, FK linkage incl. schedule_id) |
| `videos` | Videos (YouTube embed URL) |
| `audit_logs` | Audit trail (privilege changes, soft deletes via DB trigger) |
| `bookmarks` | User bookmarks (RLS: self-only) |
| `*_history` (x5) | Change history (auto-saved on UPDATE/DELETE via DB trigger) |

### Views

| View | Purpose |
|------|---------|
| `player_batting_stats` / `player_pitching_stats` | 旧集計 view（元の `at_bats` / `pitching_logs` が空のため未使用。集計はアプリ側で game_player_* から作る） |
| `season_aggregates_batting` / `season_aggregates_pitching` | per-game データの無い年度のシーズン通算 (2024) |
| `players_public` | Anon-readable roster (sensitive cols filtered, active + non-deleted + non-guest) |
| `attendances_with_user` | Attendance joined with member display name |
| `survey_responses_with_user` | Survey responses + 回答者名 / 背番号 (names_public=false で NULL 化) |
| `lineup_news` | Anon teaser of published lineups (schedule_id/opponent/game_date, starters/bench 除外, home 新着情報用) |
| `manager_comment_news` | Anon teaser of manager comments (body/title 除外, home 新着情報用) |
| `schedule_news` | Anon teaser of upcoming games (notes/created_by 除外, home 新着情報用) |
| `results_news` | Anon teaser of game results (note/inning_scores 除外, home 新着情報用。新着には試合日が今年＝1〜2 月は直近 60 日も＝の試合だけ出す。過去の試合を直しても「試合結果更新」として湧かない。新着の試合結果には大会の短い色枠〈ワイワイ／区民大会／練習試合〉を付ける＝view に種別が無いので、出す結果の分だけ `results` から引く・2026-11-15) |
| `*_with_author` | Content joined with author display name + `updated_by` |

### DB Functions & Triggers

| Function | Type | Purpose |
|----------|------|---------|
| `get_user_role()` | RLS | Get current user's role |
| `is_admin()` | RLS | Check if admin |
| `is_editor_or_above()` | RLS | Check if editor+ |
| `is_member_or_above()` | RLS | Check if member+ |
| `handle_new_user()` | Trigger | Auto-insert `user_roles(role='viewer')` on new OAuth signup |
| `log_user_roles_change()` | Trigger | Record role changes to `audit_logs` (with `auth.uid() IS NOT NULL` guard) |
| `log_soft_delete()` | Trigger | Record soft deletes to `audit_logs` |

### Key Design Decisions

- **Soft delete** on all content tables (`deleted_at` column) with 7-day auto-purge
- **DB triggers** for `updated_at`, `updated_by` (server-side via `auth.uid()`), audit logging, and history snapshots
- **`auth.users` trigger** auto-inserts `viewer` on new OAuth signup, with `auth.uid() IS NOT NULL` guard so anon-path signup INSERTs are not blocked by audit-log RLS
- **Editor delete policy**: `game_player_batting` / `game_player_pitching` DELETE は `is_editor_or_above()`（手入力ページで row 削除でき、累計の二重計上を防ぐ）
- **DB functions** for RLS: `get_user_role()`, `is_admin()`, `is_editor_or_above()`, `is_member_or_above()`
- **Versioned migrations** in `supabase/migrations/`

---

## CI/CD & Automation

| Workflow | Trigger | What it does |
|----------|---------|-------------|
| **Member Request PR** (public-cron) | Google Form (GAS → Vercel proxy → `repository_dispatch` to yokohama-funnies-public-cron) | GitHub App installation token を mint → private repo の `config/members.yml` を編集する PR を自動作成、admin へ Gmail 通知 |
| **Sync Member Roles** (public-cron) | `*/5 * * * *` polling | App token で `config/members.yml`（既存ロスター）+ `config/members/<uid>.yml`（申請ごと 1 ファイル）を fetch → union → Supabase `user_roles` に diff 同期（idempotent、昇格検出時のみ GAS Gmail で承認通知）。mass-demote safety guard で誤設定時の会員一斉降格を防止 |
| **Health Check** (public-cron, monitoring) | Hourly | 4 probe（Vercel proxy dispatch / health-check-ack freshness / GAS gas-heartbeat freshness / feedback Web App secret-match。 Google 側 transient 誤発報回避に **3 回リトライ + 単発失敗は warning のみ・secret 不一致のみ hard fail**）、異常時 admin に Gmail |
| **Weather Warm / Keep Alive** (public-cron) | `*/30` + 週次 | `/weather` の ISR cache を warm + 週次で `/results` を開いて SSR で DB を読ませる（Supabase auto-pause 回避、anon key 不要）。2026-11-10 に `/schedule` から変更（`/schedule` は会員限定になり、未ログインはログイン画面へ送られて DB に届かないため） |
| **Update README Stats** (public-cron) | Monthly (1st, JST 09:00) / manual | ファイル数・LOC・ページ数・table 数等を算出し `<!--stat:KEY-->` マーカーを private + docs README に同期 |

All workflows use **minimal `permissions`** (principle of least privilege).

### Google Apps Script Integrations

| Script | Purpose |
|--------|---------|
| `gas-member-form/` | 会員申請 onFormSubmit → Vercel proxy `/api/gas-proxy/dispatch` → PR auto-creation（HMAC `WEBHOOK_SECRET`、no PAT in GAS）。送信が一時的に失敗したら 3 回まで試し、だめなら管理者にメールで知らせる。記録用シートへの書き込みに失敗しても、メールまで進む（2026-12-24）。フィードバック通知 `doPost` + `hourlyHealthCheck` heartbeat も兼務 |

---

## Security

| Measure | Implementation |
|---------|---------------|
| **Row-Level Security** | All tables. `members_posts`: member+ read. Private storage bucket with signed URLs |
| **Server-only admin client** | `import "server-only"` prevents client-side import of service_role key |
| **Auth callback validation** | Open redirect prevention in `/auth/callback` |
| **Workflow permissions** | Every GitHub Actions workflow declares minimal permissions |
| **Privacy-first membership** | Personal names are not kept in the repo (`config/members*` stores UID + 背番号 only) |
| **アクセス解析** | オプトアウト方式（既定 ON・外部送信内容を privacy に開示・利用者はいつでも計測停止可能）。個人を直接特定する情報は送信しない |
| **GitHub App authentication** | `yokohama-funnies-bot` GitHub App の Installation token 方式（classic PAT を保持しない）。token は 1h 自動更新、permission は narrow scope |
| **Secret centralization** | GAS は Vercel proxy に HMAC `FEEDBACK_GAS_SECRET` で authenticate するのみで GitHub 認証情報を保持しない。サーバ側クレデンシャルは Vercel env (Sensitive) に集約 |
| **Audit log tamper resistance** | `audit_logs_insert` RLS policy uses `WITH CHECK (user_id = auth.uid())`。`log_user_roles_change` trigger は `auth.uid() IS NOT NULL` guard を持ち、anon-path の OAuth signup INSERT を audit-log RLS で block しない（migration 047 で「Database error saving new user」を完全 fix） |
| **Source secret leak prevention** | `gitleaks` GHA が main push / PR / 手動実行で全履歴スキャン。スキャンは基本 GitHub Actions 無料枠（`ubuntu-latest`, x86_64）で走り、 無料枠枯渇等で hosted job が起動できない時は RPi5 self-hosted runner（`rpi5-funnies`, arm64）に自動 fallback してスキャンが途切れない（primary は `continue-on-error` + クリーン通過時のみ立つ output で gate するため、 実 secret 検出時も fallback が走り検知を維持）。binary は x86_64/arm64 とも SHA256 検証で取得（supply-chain 防御）。`.gitleaks.toml` は `NEXT_PUBLIC_*` placeholder を allowlist。GitHub native Secret Scanning / Push Protection は free plan の private repo では使えないため gitleaks が唯一の検知層 |
| **Env file 規約** | `.env.production` は `NEXT_PUBLIC_*` のみ（client 公開前提値）。service_role / DB password / admin token 系は GH Actions secrets / Vercel env のみ |
| **AI crawler blocking** | Vercel Firewall denies known AI crawlers at the edge and challenges suspected bots, on top of `robots.txt`. Search engines and the site's own automation (GAS, cron, health checks) are let through. Since 2027-01-01 access from outside Japan is limited to logged-in members (the login page stays reachable); search engines and link previews are exempt |
| **Silent-fail monitoring** | 会員申請 + フィードバックの通知経路全段を `health-check.yml` で hourly 検査 + GAS `hourlyHealthCheck` から内側 probe (Vercel heartbeat、 毎時実行をまたいだ連続失敗カウンタ `evaluateProbe_` で debounce = 単発の transient は次の毎時実行で自己回復するため無音、 連続 2 回 ≒2 時間継続で初めて通知し誤発報を抑制)、異常時は admin へ Gmail |
| **Dependency vulnerability management** | 2026-06-10 全数監査 (姉妹サイトと同時): 本番依存パッケージを OSV.dev (Google 脆弱性DB) で照会し、next 15.5.14 の既知脆弱性 14 件 (HIGH: middleware/proxy バイパス GHSA-267c-6grr-h53f / GHSA-26hh-7cqf-hhc6 / GHSA-492v-c6pp-mqqv、DoS、SSRF ほか) を検出 → 即日 next 15.5.18 / ws 8.21.0 へ bump。本サイトは認可を middleware で行うためバイパス系は直撃構成だった (データ自体は RLS の defense-in-depth で保護)。2026-07-05、残存の moderate 3 件 (postcss XSS・js-yaml DoS・brace-expansion DoS。いずれもビルド/開発時のみで実行時露出なし) を `package.json` の `overrides` で patched 版に固定して解消 (`npm audit` = 0 / Dependabot open = 0)。2026-07-27、high 4 系統を解消: **sharp 0.35.3** (GHSA-f88m-g3jw-g9cj = libvips CVE-2026-33327/33328/35590/35591。直接依存を上げるだけでは不足で、next が同梱する nested sharp 0.34.5 も `overrides` で巻き取る必要があった)、**next 15.5.22** (SSRF・DoS・cache confusion 等 8 勧告が <15.5.21 対象。16 系はメジャーのため据え置き)、**postcss 8.5.23** (2026-07-05 に固定した 8.5.16 が新勧告 <=8.5.17 の範囲に入っていた＝過去に潰した override も再検証が要る)、**brace-expansion 1.1.16**。`npm audit --omit=dev` = 0 / Dependabot open = 0、Vercel deploy も success。残る brace-expansion の勧告 (範囲 <=5.0.7 で 1.x 系も semver 上は該当) は lint 専用で本番バンドルに載らず、eslint-plugin-import / react / jsx-a11y が最新版でも minimatch@^3 依存のため上流に修正版が存在しない (minimatch を上げると CJS export が関数でなくなり plugin が壊れる)。glob パターンは自前の eslint 設定由来で攻撃者の制御下にないため tolerable_risk として dismiss、上流が minimatch を上げたら再評価。**2026-09-12**: Dependabot の security updates (`automated-security-fixes`) が**無効のままだった**ことが判明し有効化した＝それまでは**警告が出ても自動 PR が 1 本も立たない**状態だった。あわせて `.github/dependabot.yml` を追加 (毎週月曜 04:00 JST・npm と github-actions・group は minor/patch)。critical 2 件 (next <15.5.24 の 2 勧告) は **next 15.5.24** へ上げて解消。**high 1 件 (sharp <0.35.4) も同日に解消**＝`^0.35.3` が既に 0.35.4 を許容していたのでロックファイルを再解決した (PR #60 → main `b4c08f3b`。CVE を抱える `@img/sharp-libvips-*` は 1.3.2→1.3.3)。**現在 open の alert は 0 件**。Dependabot PR はメジャー更新のみが開いたまま (typescript 5→7 / @types/node 22→26 / eslint-config-next 15→16 / eslint 9→10 / actions/checkout 4→7 の 5 本)。同日さらに group PR (npm 9 件) を取り込んだ (#55 → main `7114f8d7`)。この PR は Vercel のビルドが連続失敗していたが、原因は API の破壊ではなく**型の厳格化**だった＝`@supabase/supabase-js` 2.116 が同梱する `postgrest-js` が `RejectExcessProperties` を導入し、union 型のオブジェクトを `.insert()` に渡すと先頭の枝が他の枝を弾く。`app/edit/media/page.tsx` の `parseLinkValue` が戻り型を宣言しておらず union に推論されていたため、**戻り型を明示する 1 行**で解消した (#63 → main `d72e80b4`)。Vercel のログを人に頼まず、RPi5 で実ビルドして**赤 (rc=1) と緑 (rc=0) を同じ head の上で測ってから**直している。判定では **`@supabase/ssr` 0.6.1→0.12.7 を「メジャー相当」として確認した**＝0.x はマイナーでも破壊してよい規約で、しかも認証 cookie を扱う層のため。release note 0.7〜0.12 に BREAKING が 0 件であること、cookie の実装が全ファイル `getAll`/`setAll` で既知の破壊 (`get`/`set`/`remove` の廃止) に非該当であることを確かめ、merge 後は**本番を実際に踏んで**確認した (`/` 200 / `/edit` が 307 → `/login` / `/api/storage-usage` が 401)。このリポジトリには依存を検証する CI が無く、PR の門は Vercel のビルドと CodeRabbit と gitleaks なので**自動 merge は意図的に入れていない**（取り込み基準＝全 check 緑・security 関連・メジャーでない）。**2026-12-25**: next を **15.5.31**（安全の更新）へ上げ、画像の変換（`images.remotePatterns`）を通す先を、`*.supabase.co` からこのサイトの Supabase だけに絞った（前は、だれのプロジェクトの画像でも変換を通せた） |
| **Live-tested access control** | 2026-06-10 実環境検証: SET ROLE anon で user_roles / players は 0 行 (公開テーブルのみ可視)、書き込みポリシーは全て役割ゲート (匿名開放ゼロ)、匿名アクセスで /players・/admin・/scorebooks は 307 → /login、管理系 API は 401。storage は members-docs / scorebooks が private、photos / videos のみ public (設計通り) |
| **Membership pipeline privacy** | 2026-06-11: 会員申請パイプラインから個人名を全面排除。PR タイトル・commit message・公開 Actions ログを背番号表記 (背番号未記入は UID 8桁) に修正し、過去の public run ログ 24 件を削除、既存 PR 9 件の title/body も背番号表記に改名。申請者氏名は Supabase の会員管理 (display_name) のみに保存され Git/公開面に残らない |
| **Feedback image privacy** | 2026-06-11: feedback 添付画像の保存先を public repo から **private Supabase Storage bucket `feedback-images`** + 10 年署名付き URL へ移行。ファイル名はタイムスタンプ+乱数+ASCII 化で投稿者名を含まない。E2E 検証済 (署名 URL 200 / token 無し 400 / public repo への新規追加ゼロ) |

---

## UX & Accessibility

- Mobile-first responsive design (base font 18px, line-height 1.7)
- **PC viewport typography scaling**: `sm:` / `md:` / `lg:` breakpoints で text size を段階的に拡大（mobile/sm の見え方は keep）。公開全 page を PC ブラウザで可読性のあるサイズに調整
- **Font size toggle (文字サイズ切替)**: ヘッダーに「大きく / 標準」トグルを常時表示。`html[data-font-size="large"] { font-size: 112.5% }` で rem ベースの文字・余白・アイコンをサイト全体で一括ズーム。localStorage 永続化 + `<head>` inline script で初回ペイント前に適用（フラッシュ防止）、body は px→rem 化で既定サイズは従来値（mobile 18px / desktop 16px）と厳密一致
- All touch targets >= 44px
- Dark mode with full color sweep (league badge sky-200, tournament badge rose-200, attendance pill emerald/amber/rose-200, calendar 土曜 + 天気 min temp blue-300 で navy bg 上の視認性確保)
- `aria-label` on result badges (Win/Loss/Draw)
- **トップの見出し**: 日本語だけにし、各見出しの終わりに「○○をぜんぶ見る」ボタンを置く（2026-12-28 に、英語の見出しと横に流れる CONTENTS の並びをやめた）
- **Skeleton loading**: Suspense-based skeleton UI（layout changes auto-propagate to loading state, verified by Playwright e2e）
- **Unsaved warning**: Click capture intercepts navigation on edit pages
- **Share button**: Web Share API (mobile native share sheet) with LINE fallback (desktop)
- **Google Calendar button**: One-tap calendar registration from schedule detail (URL scheme, no API key)
- **LINE browser support**: Auto-detect LINE in-app browser on login — redirects to external browser for Google OAuth compatibility
- **Safe delete UX**: Delete buttons hidden from list views, accessible only after entering edit mode, always followed by a confirmation modal
- **Scroll-to-top fix**: `window.scrollTo({ behavior: 'auto' })` 明示で PageTransition remount と scroll-behavior:smooth の干渉を解消
- アクセス解析はオプトアウト方式（同意ポップアップ廃止・GA4 は既定で計測・プライバシー / 設定ページから停止可能）
- 公開アクセス解析ページ `/insights`（GA4 Data API・日別 PV / 人気ページ / 参照元 / 端末）
- Error boundaries (`error.tsx` / `global-error.tsx`)

---

## Page Structure

```
Public
  /                        Top page (recent games + news + upcoming events (members) + photos + about + weather + roster)
  /about                   About the team
  /results                 Game results (filter: ワイワイ/区民大会/練習試合/その他)
  /results/[id]            Game detail (photos, inline stats, scorebook viewer, manager comment)
  /schedule                Upcoming events
  /schedule/[id]           Event detail (weather forecast + calendar registration)
  /announcements           News
  /announcements/[id]      News detail
  /gallery                 Photo gallery (folder view)
  /league                  League info
  /players/[id]            Player detail
  /search                  Cross-table full-text search
  /weather                 Venue weather forecast (3-day + hourly + WBGT)
  /ballparks               Ballpark dimensions compared on aerial photos
  /glossary                Glossary of batting / pitching stats
  /privacy                 Privacy policy
  /feedback                Feedback form (Google login required)

Auth / Member
  /login                   Google OAuth login
  /account                 Profile (背番号 input), analytics opt-out
  /insights                Public access-analytics dashboard (GA4 Data API)
  /bookmarks               Saved articles
  /attendances             Attendance response
  /members-only            Hub
  /members-only/players    Player roster
  /members-only/stats      Per-player stats (batting/pitching tabs + season filter + sortable)
  /members-only/posts      Members-only posts (会計記録 / 連絡事項)
  /members-only/duties     Team duties by season (editor edits the grid)
  /members-only/kiyaku     Team bylaws and award criteria
  /members-only/parking    Parking-fee claims (receipt required, editor approves)
  /scorebooks/[result_id]  Scorebook viewer + editor upload

Editor (8 pages)
  /edit/results            Game results CRUD
  /edit/schedule           Events CRUD
  /edit/announce           Announcements CRUD
  /edit/media              Photo management
  /edit/game-stats         Per-game stats input hub + [result_id]
  /edit/manager-comment    Manager comment CRUD
  /edit/team-message       Home team message
  /edit/kaikei             会計（収支の入力）+ /report 収支報告書 + /budget 予算案
  /edit/account            (editor account utilities)

Admin
  /admin                   Dashboard
  /admin/roles             User role management
  /admin/trash             Soft-deleted items (restore/permanent delete)
  /admin/audit             Audit log viewer
  /admin/settings          Site settings (GA4 measurement ID etc.)
```

---

## Design

| Element | Value |
|---------|-------|
| Primary color | Navy `#1e3a8a` (team color) |
| Accent | Orange `#ea580c` |
| Background (light) | White `#ffffff` + section-alt sky-blue `#dbeafe` (blue-100) + border slate `#cbd5e1` |
| Mobile font | 18px / line-height 1.7 |
| Layout | Photo Magazine style — full-width hero (`h-[85vh]`) + bottom-aligned title + 日本語の見出しと「ぜんぶ見る」ボタン + 大型 Card (`rounded-3xl border-2 shadow-md`) |
| Fonts | Zen Maru Gothic (Japanese 丸ゴシック) + Fredoka (Latin) |
| GameType badge | ワイワイリーグ = navy (`bg-team/15`) / 区民大会 = rose / その他公式戦 = orange / 練習試合・その他 = gray |
| Loading icon | `public/cap.png` (background 透過済、帽子シルエットのみ回転)、OG image にも同じ cap を中央配置 |
| CSS Architecture | Tailwind CSS 4 `@theme` with CSS variables for light/dark |
| Component library | Custom (no external UI framework) |

---

## Top Page Composition

Hero → トップ通知バー（最新の新着情報 1 件）→ 最近の試合（今年の勝敗＋直近 3 試合）→ 新着情報（お知らせ + 監督メッセージ + オーダー表 + 試合予定 + 試合結果〈オーダー表・試合予定は会員だけ〉を *_news view で合流。お知らせ行は複製しない）→ 今後の予定（会員だけ）→ 活動の様子（写真）→ チーム紹介 → 球場の天気（横浜スタジアム 3 日分・押すと /weather へ）→ チームの一言 → 選手一覧（最初は折りたたみ）

なお試合予定 (一覧・詳細) には試合当日の天気を「試合日」ラベル付きで表示し、試合の 16 日前から出る (Open-Meteo 無料枠上限)。会場座標は球場マスタ (`lib/venues.ts`) で解決する。
