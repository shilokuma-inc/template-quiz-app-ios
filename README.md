# QuizTemplateApp

Quiz App Template for iOS (SwiftUI)

クイズアプリを量産するための GitHub テンプレートリポジトリです。
[template-app-ios](https://github.com/shilokuma-inc/template-app-ios) をベースに、SwiftUI のプロジェクト一式と、ビルド・テスト・Archive・TestFlight 配信までの GitHub Actions ワークフローを含みます。

出題・進行・スコア・ランキング・標準画面は [QuizKit](https://github.com/shilokuma-inc/quiz-kit)（Swift Package）が持ちます。
新しいクイズアプリで書き換えるのは、次の 3 つだけです（「9. 新しいクイズアプリにする」）。

- `QuizTemplateApp/AppConfig.swift`
- `QuizTemplateApp/Content/`
- `AppStore/`

雛形の中身は、都道府県 → 県庁所在地の 4 択クイズ（47 件・日本語 / 英語）です。

## Environment

- Xcode 26.6
- iOS 17.0 以上
- Swift 6（Swift 6 言語モード / Strict Concurrency）
- SwiftUI / Swift Testing / XCTest（UI テスト）
- SwiftLint 0.65.1（Build Tool Plugin。バイナリだけを配布する [SwiftLintPlugins](https://github.com/SimplyDanny/SwiftLintPlugins) 経由）

## Status

<div style="margin:0px;padding:0px;">
  <table width="98%" style="border-collapse: collapse;border:2px double #000080;text-align:center;margin:auto;">
    <tbody>
      <tr>
        <td style="border:2px double #000080;">branch \ workflow</td>
        <td style="border:2px double #000080;">Build</td>
        <td style="border:2px double #000080;">Archive</td>
        <td style="border:2px double #000080;">Upload</td>
      </tr>
      <tr>
        <td style="border:2px double #000080;text-align:left;">main</td>
        <td style="border:2px double #000080;text-align:center;">
          <a href="https://github.com/shilokuma-inc/template-quiz-app-ios/actions/workflows/build.yml?query=branch%3Amain">
            <img src="https://github.com/shilokuma-inc/template-quiz-app-ios/actions/workflows/build.yml/badge.svg?branch=main" alt="Build">
          </a>
        </td>
        <td style="border:2px double #000080;text-align:center;">
        </td>
        <td style="border:2px double #000080;text-align:center;">
        </td>
      </tr>
      <tr>
        <td style="border:2px double #000080;text-align:left;">develop</td>
        <td style="border:2px double #000080;text-align:center;">
          <a href="https://github.com/shilokuma-inc/template-quiz-app-ios/actions/workflows/build.yml?query=branch%3Adevelop">
            <img src="https://github.com/shilokuma-inc/template-quiz-app-ios/actions/workflows/build.yml/badge.svg?branch=develop" alt="Build">
          </a>
        </td>
        <td style="border:2px double #000080;text-align:center;">
        </td>
        <td style="border:2px double #000080;text-align:center;">
          <a href="https://github.com/shilokuma-inc/template-quiz-app-ios/actions/workflows/upload.yml?query=branch%3Adevelop">
            <img src="https://github.com/shilokuma-inc/template-quiz-app-ios/actions/workflows/upload.yml/badge.svg?branch=develop" alt="Upload">
          </a>
        </td>
      </tr>
    </tbody>
  </table>
</div>

## テンプレートの使い方

### 1. リポジトリを作成する

GitHub の「Use this template」からリポジトリを作成し、clone します。

### 2. プロジェクト名を変更する

`QuizTemplateApp` を新しいアプリ名に一括変更するスクリプトを用意しています。
ディレクトリ・`.xcodeproj`・スキーム・ソース内の識別子・README のバッジ URL をまとめて置換します。

```bash
scripts/rename.sh MyApp
```

- アプリ名は英字で始まる英数字のみです（Swift のモジュール名になります）
- README のバッジ URL に使うリポジトリ名は `origin` から推定します。別のものを使う場合は第 2 引数で `owner/repo` を渡します
- 作業ツリーがクリーンな状態で実行し、実行後に `git diff` で差分を確認してコミットしてください

### 3. 署名情報を設定する

署名情報やバージョンは pbxproj ではなく [Configs/Project.xcconfig](Configs/Project.xcconfig) に集約しています。
リポジトリ作成後、まず以下を書き換えてください。

| 設定 | 内容 |
|---|---|
| `DEVELOPMENT_TEAM` | Apple Developer Program の Team ID |
| `APP_BUNDLE_IDENTIFIER` | アプリ本体の Bundle Identifier。テストターゲットは `.Tests` / `.UITests` を付けて自動で派生します |
| `MARKETING_VERSION` | アプリのバージョン。ビルド番号（`CURRENT_PROJECT_VERSION`）は Upload のときに App Store Connect の最新ビルドを見て Xcode が自動で増やすため、手で上げる必要はありません |
| `IPHONEOS_DEPLOYMENT_TARGET` | 最低サポート OS |

### 4. GitHub Secrets を設定する

Archive / Upload ワークフローは App Store Connect API Key で認証します。
リポジトリの Settings → Secrets and variables → Actions に以下を登録してください。

| Secret | 内容 |
|---|---|
| `EXPORT_OPTIONS` | `ExportOptions.plist` の内容。[docs/ExportOptions.sample.plist](docs/ExportOptions.sample.plist) の `teamID` を書き換えて、ファイルの中身をそのまま登録します |
| `APPLE_API_KEY_BASE64` | App Store Connect の API Key（`AuthKey_XXXXXXXXXX.p8`）を `base64 -i AuthKey_XXXXXXXXXX.p8` でエンコードした文字列 |
| `APPLE_API_KEY_ID` | API Key の Key ID |
| `APPLE_API_ISSUER_ID` | API Key の Issuer ID |

API Key は App Store Connect の「ユーザとアクセス → 統合 → App Store Connect API」で、App Manager 以上の権限で発行します。
App Store の掲載情報の反映で使う、審査の連絡先の Secrets（任意）は「8. App Store の掲載情報」を参照してください。

### 5. App Store Connect にアプリを作成する

Bundle ID・証明書・プロビジョニングプロファイルは、Export のときに API Key で自動的に作成されます（`-allowProvisioningUpdates`）。
App Store Connect でのアプリ作成だけは API で行えないため、Web 画面で行います。

アプリを作らずに `develop` へ push しても問題ありません。Upload ワークフローがアップロードの前にアプリの有無を確認し（[.github/scripts/check-app-store-app.rb](.github/scripts/check-app-store-app.rb)）、アプリが無ければ「新規アプリ」画面に入力する値（名前・バンドル ID・SKU など）を Job Summary に表示して止まります。表示された値でアプリを作成してから、ワークフローを再実行してください。

SKU は Bundle ID と同じ値にします。SKU はユーザーには見えない社内用の ID で、後から変更できないため、迷わないようにルールを固定しています。

### 6. ブランチ運用と CI

| ブランチ | Build（ビルド + テスト + SwiftLint） | Archive（IPA Export） | Upload（App Store Connect） |
|---|:-:|:-:|:-:|
| `main` | ✅ | | |
| `develop` | ✅ | | ✅ |
| `release/**` | ✅ | | ✅ |
| その他の作業ブランチ | ✅（Unit テストのみ） | | |
| Pull Request の作成時（opened / reopened / ready_for_review） | ✅ | | |
| Fork からの Pull Request | ✅ | | |
| `assets/**`（PR 用スクリーンショット置き場） | | | |
| 手動実行（workflow_dispatch） | | ✅ | ✅ |

- Upload は Archive → IPA Export を含むため、`develop` / `release/**` では Archive を別途実行しません
- `main` への push で実行するのは Build だけです。Archive は Actions タブから手動で実行します（Run workflow）。Upload は手動でも実行でき、作業ブランチを TestFlight で確認したいときは、そのブランチを選んで実行します
- リポジトリ変数（Settings → Secrets and variables → Actions → Variables）に `ENABLE_DELIVERY=false` を設定すると Upload をスキップします（Archive は App Store Connect にアプリが無くても通るため止めません）。テンプレートリポジトリ自身はこの設定でアップロードを止めています。テンプレートから作成したリポジトリには引き継がれないため、何もしなければ従来どおり実行されます
- ドキュメントだけの変更（`**/*.md`、`docs/**`）では Build を実行しません。Upload（`develop` / `release/**` への push）は、ドキュメントだけの変更でも実行します
- 作業ブランチへの push では、時間のかかる UI テスト（`<プロジェクト名>UITests`）を省いて Unit テストだけ実行します。UI テストは Pull Request の作成時と `main` / `develop` / `release/**` への push で実行します。Fork からの Pull Request は push で実行されないため、更新（synchronize）を含むすべてのイベントで UI テストまで実行します
- Xcode のバージョンは [.github/workflows/_build.yml](.github/workflows/_build.yml) と [.github/workflows/_archive.yml](.github/workflows/_archive.yml) の `xcode-version` で固定しています。Environment の更新時はあわせて変更してください

### 7. PR 本文のスクリーンショット

UI の見た目が変わる変更では、Before / After のスクリーンショットを PR 本文に添付します。

- 画像は PR の diff を汚さないよう **`assets/issue-<Issue番号>` ブランチ**に置き、PR 本文からは raw URL で参照します
  - 例: `https://raw.githubusercontent.com/<owner>/<repo>/assets/issue-12/12/before.png`
  - このブランチは [.github/workflows/cleanup-assets-branch.yml](.github/workflows/cleanup-assets-branch.yml) が PR のマージ時に自動削除します。削除するのは、PR 本文の行頭（箇条書きの `- ` は可）にある `resolve #<Issue番号>`（`resolves` / `resolved`・`close` 系・`fix` 系でも可）と番号が一致するブランチだけです。PR テンプレートの「関連するISSUE」の書き方のままで条件を満たします。これらのキーワードが行頭に無い場合や、ブランチ名がこの規約から外れる場合は削除されないので注意してください
  - 削除後は PR 本文の画像が表示されなくなります。画像はレビューのためのもので、マージ後に残す必要はないという前提です。残したい画像は、マージ前に Issue や PR のコメントへ直接添付してください
- Before / After は表で横に並べ、同一条件（同じ端末・OS・外観モード・データ状態）で撮影します
- 影響する画面が複数ある場合は画面ごとに用意します。新規画面で Before が無い場合は「なし」と書きます

### 8. App Store の掲載情報（スクリーンショット・説明文・App 情報・ヘッダー）

App Store のプロダクトページに載せるものは、`AppStore/` の JSON を元ネタにして、手動実行のワークフローで App Store Connect に反映します。
反映先は「編集できる状態のバージョン」だけで、審査中・配信済みのバージョンには触りません。
どのワークフローも、リポジトリ変数 `ENABLE_DELIVERY=false` のリポジトリ（テンプレート自身など）では反映しません。

| ワークフロー | 反映するもの | 元ネタ | ランナー |
|---|---|---|---|
| `Screenshots/App Store` | スクリーンショット（iPhone 6.9 inch / 6.3 inch / iPad 13 inch / iPhone Duo × 各言語） | `AppStore/screenshots.json` / `AppStore/languages.json` / `AppStore/app.json` | 撮影だけ macOS、縮小と反映は ubuntu |
| `Metadata/App Store` | 名前・サブタイトル・説明文・キーワード・プロモーションテキスト・最新情報・URL・プライバシーポリシーの URL・著作権、カテゴリ・コンテンツの権利・年齢制限・App Review に関する情報・価格と配信状況（既定は dry-run） | `AppStore/metadata/*.json` / `AppStore/app_info.json` | ubuntu |
| `Creative assets/App Store` | プロダクトページのヘッダーと検索結果のクリエイティブアセット（既定は dry-run） | `AppStore/creative_assets.json` / `AppStore/creative/<言語>/` | ubuntu |
| `Verify/App Store metadata` | PR で、文字数の上限・App 情報の書き方・撮影設定・撮影モードの Scene との対応を検査する | `AppStore/**` | ubuntu |

**スクリーンショット**

- 撮影はアプリの撮影モード（[QuizTemplateApp/Screenshot/ScreenshotDemo.swift](QuizTemplateApp/Screenshot/ScreenshotDemo.swift)）で行います。`Tools/capture_screenshots.sh` が `-screenshot-demo -screenshot-scene <名前>` と言語を起動引数で渡し、アプリはデモデータで目的の画面を開きます
- 画面を足すときは、`ScreenshotDemo.Scene` に case を足し、`QuizTemplateApp.swift` の `rootView` で開く画面を返し、`AppStore/screenshots.json` の `scenes` に同じ名前を足します（1 表示サイズにつき 10 枚まで）
- 撮るのはリリースのときだけです。`release/**` ブランチを選んで手動実行します（それ以外のブランチでは止まります）
- macOS ランナーの枠を開発のビルドと取り合わないよう、撮影は 1 本ずつ流します。6.3 inch（`deriveFrom`）は撮らずに 6.9 inch を ubuntu で縮めて作り、App Store Connect への反映も ubuntu で行います
- iPhone Duo は Xcode 27.1 と iOS 27.1 のランタイムが要るので、`xcode-27` のランナーで撮ります（`screenshots.json` の `runsOn` / `xcodeVersion`）
- 手元で撮るなら `Tools/capture_screenshots.sh APP_IPHONE_67 ja`（出力は `build/screenshots/`）
- 反映は全言語を上げてから、Apple 側の取り込みをまとめて 20 分まで待ちます。同じ画像（順番とチェックサムが一致）が載っている言語は、上げ直さずに取り込みの完了を待つだけにします
- 反映だけが失敗したとき（Apple 側の取り込みが 20 分で終わらないなど）は、撮り直さずに、入力 `from_run` にその実行の ID を入れて流し直します。その実行の artifact を反映し、同じ画像が載っている言語は上げ直さずに取り込みの完了を待ちます（どのブランチからでも動きます。撮影元は `release/**` の実行に限ります）
- 流し直しても同じ画像の取り込みが何時間も終わらないときは、Apple 側で止まっています。入力 `reupload_pending` をオンにすると、取り込みが終わっていない画像を含むセットを消して上げ直します

**名前・説明文・最新情報**

- `AppStore/metadata/<言語>.json` と `shared.json` に書きます。テンプレートの仮の文言（`TODO:`）が残っているあいだは反映できません
- 「このバージョンの最新情報」は `whatsNew` に `{"version": "1.1.0", "text": "…"}` の形で書きます。`version` が反映先のバージョンと一致するときだけ書き込むので、リリースごとに両方を書き換えます（最初のバージョンには最新情報の欄がありません）
- 名前（`name`）・サブタイトル（`subtitle`）も言語ごとの JSON に書きます（どちらも 30 字まで）。App Store Connect では「App 情報」の項目で、説明文とは別の場所（`appInfoLocalizations`）に書き込みます。アプリを作ったときの言語（日本語）以外は、App Store Connect に App 情報の言語が無いので、`missing_locales` を `create` にして追加します。追加するには `name` が要ります
- `shared.json` の `privacyPolicyUrl`（プライバシーポリシーの URL。すべてのアプリで必須）は全言語に、`copyright`（著作権。既定は `© 2026 Takumi Muraishi`）はバージョンに書き込みます。shilokuma のアプリのプライバシーポリシーは [shilokuma-inc/shilokuma-web](https://github.com/shilokuma-inc/shilokuma-web) の `privacy/apps.json` にアプリを足して `https://shilokuma.jp/privacy/<slug>/` に置きます

**App 情報・審査の情報・価格と配信状況**

- `AppStore/app_info.json` に書き、`Metadata/App Store` が説明文の後に続けて反映します（`Tools/upload_app_info.py`）

| 項目 | JSON のキー | 書き込み方 |
|---|---|---|
| カテゴリ | `primaryCategory`（必須）・`secondaryCategory`・`primarySubcategories` / `secondarySubcategories` | カテゴリの ID（`GAMES`・サブカテゴリの `GAMES_TRIVIA` など）で書きます。ID が違えば、使える一覧を出して書き込む前に止まります。サブカテゴリの無いカテゴリ（`EDUCATION` など）にしたら `primarySubcategories` は消します（カテゴリを変えたときは、書いていない古いサブカテゴリを App Store Connect からも外します） |
| コンテンツの権利 | `contentRightsDeclaration` | 第三者のコンテンツを使わないなら `DOES_NOT_USE_THIRD_PARTY_CONTENT` |
| 年齢制限 | `ageRating` | 質問ごとの回答。テンプレートはすべて「なし」（4+）なので、広告（`advertising`）・ほかの人の投稿（`userGeneratedContent`）などをアプリに合わせて見直します。質問が漏れていると PR の検査で落ちます |
| App Review に関する情報 | `review`（`demoAccountRequired`・`notes`） | 連絡先とデモアカウントは JSON に書かず、下の Secrets から渡します。値はログに出しません |
| 価格 | `pricing` | **App Store Connect で未設定のときだけ**無料にします。設定済みなら触りません |
| 配信状況 | `availability` | **App Store Connect で未設定のときだけ**、すべての国と地域（`"ALL"`）か指定した国と地域で配信します。設定済みなら触りません |

- 価格と配信状況は、最初のリリースの前に一度だけ決める項目です。JSON を書き換えても配信中のアプリの価格や配信先が変わらないよう、設定済みなら書き込みません。変えるときは App Store Connect の「価格および配信状況」で行います
- App Review に関する情報の連絡先は、次の Secrets から渡します。Organization の Secrets に登録しておくと、テンプレートから作ったリポジトリすべてで使われます。登録していなければ連絡先は書き込まず、Job Summary の「審査に出す前に App Store Connect で入力が要るもの」に出ます

| Secret | 内容 |
|---|---|
| `APP_REVIEW_CONTACT_FIRST_NAME` / `APP_REVIEW_CONTACT_LAST_NAME` | 審査の連絡先の名・姓 |
| `APP_REVIEW_CONTACT_PHONE` | 審査の連絡先の電話番号（`+81 90 1234 5678` のように国番号から） |
| `APP_REVIEW_CONTACT_EMAIL` | 審査の連絡先のメールアドレス |
| `APP_REVIEW_DEMO_ACCOUNT_NAME` / `APP_REVIEW_DEMO_ACCOUNT_PASSWORD` | デモアカウント（`review.demoAccountRequired` が `true` のアプリだけ。リポジトリの Secrets に登録します） |

**プロダクトページのヘッダーと検索結果**（[App Store asset best practices](https://developer.apple.com/app-store/asset-best-practices/)）

- iOS 27 / iPadOS 27 以降の App Store では、スクリーンショットとは別に、プロダクトページのヘッダー（21:9、3840x1646）と検索結果（3:2、3840x2560）に画像を載せられます
- 元は [AppStore/creative/src/creative.html](AppStore/creative/src/creative.html)。色と文言（`TODO:`）をアプリに合わせて書き換え、6.9 inch のスクリーンショットを撮ってから `Tools/render_creative_assets.sh build/screenshots/APP_IPHONE_67` で書き出し（Google Chrome を使います）、画像もコミットします
- 端末の枠（`.phone`）は 6.9 inch の iPhone の実物（画面のまわりは片側 2.1mm・画面の角は 62pt）に合わせ、端末の幅から `phone()` で px に直して描きます。枠の寸法に CSS の `%` は使いません。`padding` の `%` は端末ではなく画面全体（3840px）の幅に対する割合になって枠が太くなり、`border-radius` の `%` は角が楕円になって画面の角と同心にならないためです（以前はこれで、枠が実物の 3 倍ほどの太さになっていました）
- ヘッダーは初めて来た人にアプリのいちばんの価値を 1 つだけ、検索結果は何をするアプリかを実際の画面と一緒に伝えます。端末によって左右が切れるので、大事なものは中央に寄せます。他社のロゴ・価格・URL・受賞歴は入れません
- `Creative assets/App Store` を `ref-data` → `dry-run` → `upload` の順に流して反映します。置き場所のグループと画像の仕様は、App Asset Library の参照データから引きます
- `upload` は全言語の画像を上げてから、Apple 側の処理をまとめて 30 分まで待ちます。待ちが切れても、処理が終わった画像は配置してから失敗にします。そのまま流し直せば、前回上げた同じ画像を使って続きから待ちます。何時間たっても処理中のままなら、入力 `reupload_pending` をオンにして、止まった画像を消して上げ直します
- Asset Library の画像の参照名（`referenceName`）はライブラリの中で一意です。以前は「置き場所 言語 バージョン」だけで名前を付けていたので、同じバージョンに上げ直すと前回の画像と名前が重なり、`409 ENTITY_ERROR.ATTRIBUTE.INVALID.DUPLICATE` で止まりました。今は、参照名に画像の MD5 の先頭 8 文字を入れ、同じ名前の画像があれば上げ直さずに使います（2026-11 に idfa-vault-ios・prime-pick-ios で起きました）
- 反映したら、App Store Connect のプレビューで iPhone / iPad の見え方を確かめてから審査に出します

**審査に出す前に App Store Connect で手入力するもの**

API が無い・アカウントで一度だけ行うなど、ワークフローで反映できないものです。

| 項目 | 理由・手順 |
|---|---|
| アプリの作成（名前・プライマリ言語・バンドル ID・SKU） | API で作れません。「5. App Store Connect にアプリを作成する」の手順で、Upload の Job Summary に出る値で作ります |
| App のプライバシー（収集するデータの申告） | API がありません。[QuizTemplateApp/PrivacyInfo.xcprivacy](QuizTemplateApp/PrivacyInfo.xcprivacy) とプライバシーポリシーに合わせて「App のプライバシー」で答え、公開します |
| ビルドの選択と審査への提出 | リリースの判断なので人が行います。輸出コンプライアンスは [QuizTemplateApp/Info.plist](QuizTemplateApp/Info.plist) の `ITSAppUsesNonExemptEncryption`（`false`）で申告済みなので、聞かれません |
| デジタルサービス法（EU）の取引業者の情報 | アプリごとではなくアカウントで一度だけ行います（「ビジネス」）。登録済みなら不要です |

流す順は、`Metadata/App Store` を dry-run で実行して Job Summary の差分を確かめ → `dry_run` を外して実行 → 最後に出る「審査に出す前に App Store Connect で入力が要るもの」を App Store Connect で埋める、です。

### 9. 新しいクイズアプリにする

1〜5 の手順でリポジトリを用意したら、次の順で中身を差し替えます。

**1. データセット（`QuizTemplateApp/Content/quiz-items.json`）**

1 件が 1 問の元になる表です。都道府県の例は次の列を持ちます。

| 列 | 中身 |
|---|---|
| `id` | 通し番号 |
| `name` | 問題として見せる値 |
| `answer` | 正解。選択肢に並ぶ値 |
| `group` | 誤答を選ぶときのまとまり |
| `level` | 難しさ |

- `name` / `answer` は、`AppStore/languages.json` の言語（ja / en）ごとに書きます
- 国旗クイズなら、`name` に国旗の画像名、`answer` に国名、`group` に地域を入れます
- 列を足すときは [QuizTemplateApp/Content/QuizItem.swift](QuizTemplateApp/Content/QuizItem.swift) にも足します
- 件数を変えたら、`QuizTemplateAppTests/QuizContentTests.swift` の件数も合わせます

**2. 設定（[QuizTemplateApp/AppConfig.swift](QuizTemplateApp/AppConfig.swift)）**

| 項目 | 内容 |
|---|---|
| `theme` | 色・書体・角丸・間隔（QuizKit の `QuizTheme`） |
| `title` / `subtitle` | ホームに出すアプリ名とひとこと |
| `promptView` | 問題の見せ方。画像を見せるクイズは `Image(question.prompt)` にする |
| `choiceCount` | 選択肢の数（2 択・3 択・4 択…）。並べ方は数に合わせて変わる（2 は横、3 は縦、4 以上は 2 列） |
| `questionCounts` / `defaultQuestionCount` | 練習で選べる問題数 |
| `modes` | 練習 / タイムアタック（秒数）。1 つだけなら選択を出さない |
| `difficulties` | 選べる難易度。1 つだけなら選択を出さない |
| `makeGenerator` | 難易度ごとの出題の作り方（後述） |
| `ranking` | `.none`（出さない）/ `.local`（端末の中で自分と競う）/ `.localAndGameCenter(leaderboardIDPrefix:)`（Game Center でも競う） |

`makeGenerator` では、難易度ごとに次の 3 つを決めます。

- データセットのどの列を問題・答えにするか
- どの行を出すか
- 誤答をどう選ぶか

都道府県の例は次のとおりです。

| 難易度 | 出す行 | 誤答 |
|---|---|---|
| やさしい | 全件 | ランダムに選ぶ |
| ふつう | 全件 | 同じ地方から選ぶ |
| むずかしい | 県名と違う名前の市だけ | 同じ地方から選ぶ |

文言（モード名・ボタン）は `QuizTemplateApp/Localizable.xcstrings` で翻訳します。

**3. 見た目をさらに変えたいとき**

| 変えたいもの | 変える場所 |
|---|---|
| 問題の見せ方・選択肢の並べ方 | `AppConfig.promptView` と、[QuizTemplateApp/Screens/PlayView.swift](QuizTemplateApp/Screens/PlayView.swift) の `QuizPlayView` に渡す `layout` / `choiceLabel` / `status` |
| 画面の構成そのもの | `Screens/` の画面を書き換える。進行は `QuizSession` を観察するだけで動く（QuizKit の README の「見た目の差し替え」） |

**4. Game Center のランキング（使うときだけ）**

1. `AppConfig.ranking` を `.localAndGameCenter(leaderboardIDPrefix: "<Bundle ID>.")` にする
2. Xcode の Signing & Capabilities で Game Center を足す
3. App Store Connect でリーダーボードを作る。ID は `<leaderboardIDPrefix><PlaySetting.leaderboardKey>`（`.` は `_`）で、例は `<Bundle ID>.practice_10_normal` / `<Bundle ID>.timeAttack30_hard`

**5. 広告**

テンプレートには広告を入れていません。子ども向けのアプリでも使えるようにするためです。広告を出すアプリだけが SDK を足し、次の 3 つを更新します。

- PrivacyInfo
- `AppStore/app_info.json` の年齢制限（`advertising`）
- App のプライバシー

**6. 掲載情報（`AppStore/`）**

「8. App Store の掲載情報」の手順で書き換えます。撮影モードの画面は `QuizTemplateApp/Screenshot/ScreenshotDemo.swift` にあります（ホーム・出題中・結果）。

## 構成

```
.
├── Configs/                  # xcconfig（署名情報・バージョン・Deployment Target）
├── QuizTemplateApp/          # アプリ本体（SwiftUI）
│   ├── AppConfig.swift       #   アプリごとの設定（見た目・出題・ランキング）
│   ├── Content/              #   データセット（quiz-items.json）と、その型
│   ├── Model/                #   モード・難易度・1 プレイの出題（QuizKit への橋渡し）
│   ├── Screens/              #   ホーム・出題と結果・ランキング（QuizUI の標準画面で組む）
│   └── Screenshot/           #   撮影モード
├── QuizTemplateAppTests/     # Unit テスト（Swift Testing）
├── QuizTemplateAppUITests/   # UI テスト（XCTest）
├── QuizTemplateApp.xcodeproj # 共有スキーム QuizTemplateApp を含む
├── AppStore/                 # App Store の掲載情報（言語・撮る画面・説明文・クリエイティブアセット）
├── Tools/                    # スクリーンショットの撮影と App Store Connect への反映
├── docs/                     # ExportOptions.plist のサンプル
├── scripts/                  # rename.sh
├── .swiftlint.yml            # SwiftLint 設定
└── .github/
    ├── ISSUE_TEMPLATE/       # Issue テンプレート
    ├── pull_request_template.md
    ├── scripts/              # check-app-store-app.rb（App Store Connect のアプリの有無を確認）
    └── workflows/
        ├── _build.yml        # 共通処理: ビルド + テスト + SwiftLint（workflow_call）
        ├── _archive.yml      # 共通処理: Archive → Export（→ Upload）（workflow_call）
        ├── build.yml         # 全ブランチの push / Fork からの PR
        ├── archive.yml       # 手動実行のみ
        ├── upload.yml        # develop / release/** の push
        ├── app-store-*.yml   # App Store の掲載情報の反映（手動実行）
        ├── verify-app-store-metadata.yml # 掲載情報の検査（PR）
        └── cleanup-assets-branch.yml # PR マージ時に assets/issue-<番号> ブランチを削除
```

- プロジェクトはフォルダ同期グループ（Xcode 16 以降の形式）で管理しているため、ファイルの追加・削除で pbxproj は変わりません
- SwiftLint は Build Tool Plugin として全ターゲットに適用され、CI では `swiftlint lint --strict` としても実行されます。ルールは [.swiftlint.yml](.swiftlint.yml) で管理します
- CI のワークフローは `*.xcodeproj` の名前と同名の共有スキームが存在することを前提にしています
- [QuizTemplateApp/PrivacyInfo.xcprivacy](QuizTemplateApp/PrivacyInfo.xcprivacy) はプライバシーマニフェストです。UserDefaults（`@AppStorage`）の利用だけを申告しています。データの収集・トラッキング・ほかの理由の申告が必要な API を足したら、ここと App Store Connect の「App のプライバシー」を更新してください

## License

© 2026 Takumi Muraishi. All rights reserved. 詳しくは [LICENSE](LICENSE) を見てください。

- リポジトリは CI のために public にしていますが、オープンソースではありません。ソースコード・絵・App Store の掲載情報の複製、改変、再配布、ストアへの提出は、書面での許可がない限りできません（GitHub の利用規約が認める閲覧と fork は除きます）
- このリポジトリから作ったアプリの名前、アイコン、キャラクターを、ほかのアプリに使うこともできません
- フォントや音など第三者の素材は、それぞれのライセンスのままです
- 2026 年 12 月 3 日にこの表示を入れる前の版は MIT License でした。その許諾は当時の版には引き続き及びますが、この表示を入れた後に加えた内容・変えた内容には及びません

このテンプレートから作ったアプリは、この `LICENSE` と License の節をそのまま引き継ぎます。作った年が 2026 年でなければ、`LICENSE`・この節・`AppStore/metadata/shared.json` の `copyright` の年を、そのアプリの最初のリリースの年に直してください。
