# 荘司研究室ホームページ

GitHub Pages(Jekyll)で公開している研究室のホームページです。
ページはMarkdown(`.md`)で管理しています。

## 記事の書き方

### 基本方針

- **過去の記事を参考に書く。** `_posts/` にある既存の記事をコピーして書き換えるのが確実です。
- **画像はWebP(`.webp`)にする。** JPEGやPNGのままアップロードしないでください。
- **`main` ブランチに直接コミット・プッシュする**(2026年11月現在の運用)。pushするとそのまま公開されるので、できれば事前にローカルでプレビューしてください。

### ファイルの置き場所

| 種類 | パス                                    | 例                                          |
| ---- | --------------------------------------- | ------------------------------------------- |
| 記事 | `_posts/YYYY-MM-DD-記事名.md`           | `_posts/2023-09-15-DBWS2023.md`             |
| 画像 | `assets/img/posts/YYYYMMDD/画像名.webp` | `assets/img/posts/20230915/DBWS2023_1.webp` |

記事のファイル名の日付と、画像フォルダ名の日付は揃えてください。

### 記事の先頭(front matter)

記事の冒頭には次のブロックを書きます。

```markdown
---
layout: post
title: "【発表】DBWS2023で織田、稲垣が受賞しました"
categories: 発表
title_en: "[Presentation] Mr. Oda and Ms. Inagaki received awards at DBWS 2023"
---
```

- `title`:日本語タイトル。先頭に `【発表】` のようにカテゴリ名を付ける。
- `categories`:次の4つのいずれかを指定する。
  - `研究室`
  - `論文`
  - `発表`
  - `受賞`
  - `雑談`
- `title_en`:英語タイトル。先頭に `[Presentation]` のようにカテゴリの英語名を付ける。表記は同じカテゴリの過去記事に合わせる。

### 画像の貼り方

```markdown
![写真](/assets/img/posts/20230915/DBWS2023_1.webp "乾杯")
```

パスは `/assets/...` のように先頭に `/` を付けて書きます。

## メンバーの管理

メンバー一覧は `_data/members.yml` で管理しています。ここを編集すると、日本語版と英語版の両方に反映されます。
`members.html` と `en/members.md` は編集不要です。

同じ時期に進級する人を1つのグループにまとめ、学年(`grade`)はグループごとに1回だけ書きます。

```yaml
- grade: B3
  members:
    - name: 静岡 太郎
      name_en: Taro Shizuoka
      id: taro_shizuoka
      photo: taro_shizuoka.webp
```

- **追加**:該当するグループの `members` に書き足す。写真は `assets/img/members/` に、個人ページは `members/<id>.md` に置く(既存のページをコピーして書き換える)。個人ページがなければ `id` を、写真がなければ `photo` を省く。
- **9月入学など、進級時期が違う人**:同じ学年でも別のグループを作って書く。ページでは同じ学年が1つの見出しにまとまる。
- **進級**:先に卒業・修了する人を `alumni` へ移してから、その時期に進級するグループの `grade` を書き換える(`B3` → `B4` → `M1` → `M2`)。個人ページの「所属」も必要に応じて直す。
- **留年・休学**:その人を、次に同じ時期に進級するグループへ移す。
- **卒業・修了**:その人を `alumni` のグループへ移し、`note`(例:`2026年3月卒業`)と `note_en`(例:`Graduated March 2026`)を書き足す。「2025年度」のような年度ではなく年月で書き、修士は `卒業` の代わりに `修了` とする(英語はどちらも `Graduated`)。
- **削除**:`_data/members.yml` から該当者を消し、個人ページと写真も削除する。

`grade` に使える値は `_data/member_grades.yml` にあるものだけです。それ以外の値にすると一覧に表示されません。博士課程などを増やすときは、このファイルに追記します。

## ローカルでのプレビュー方法

### 初回のみ:環境構築

#### Windows

1. Rubyをインストールする

   ```powershell
   winget install RubyInstallerTeam.RubyWithDevKit.3.3
   ```

   または [RubyInstaller](https://rubyinstaller.org/downloads/) から「Ruby+Devkit 3.3.x (x64)」をインストールする。
   インストール後、**VS Codeを完全に閉じて開き直す**(PATHを反映させるため)。

2. 開発ツールを入れる

   ```powershell
   ridk install
   ```

   選択肢が出たら `3` を入力してEnter。
   終わって同じ質問が再表示されたら、何も入力せずEnterで終了。

3. 依存パッケージを入れる(リポジトリ直下で実行)
   ```powershell
   gem install bundler
   bundle install
   ```

#### Mac

1. Rubyをインストールする(Homebrewを使う場合)

   ```bash
   brew install ruby
   ```

   表示される案内に従ってPATHを設定し、ターミナルを開き直す。
   (macOS標準のRubyは使わないこと)

2. 依存パッケージを入れる(リポジトリ直下で実行)
   ```bash
   gem install bundler
   bundle install
   ```

### 毎回:プレビューの起動

1. サーバを起動する(リポジトリ直下で実行)

   ```
   bundle exec jekyll serve --livereload --baseurl=
   ```

2. VS Codeで `Ctrl+Shift+P`(Macは `Cmd+Shift+P`)→「Simple Browser: Show」→ `http://localhost:4000` を開く。
   エディタと並べておくと、`.md` を保存するたびに自動で再読み込みされる。
3. 終了するときはターミナルで `Ctrl+C`。
