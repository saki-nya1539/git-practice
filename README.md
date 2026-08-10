# git-practice

Gitのブランチ戦略・PRベース開発フローを練習するためのリポジトリです。

`calc.py` に簡単な計算関数が入っています。機能追加・修正はすべて以下の
「フィーチャーブランチ → PR → マージ → 後片付け」の流れで行います。

## なぜ`main`に直接コミットしないのか

`main`は「常に動く安定した状態」を保つのが基本です。新機能や修正は専用の
ブランチ(`feature/xxx`)で作業し、完成してからPRでレビュー→マージします。

- 作業途中の未完成コードが`main`に混ざらない
- 他の人が並行して別の変更をしても衝突しにくい
- マージ前に必ずレビューのタイミングが入る

## 一連の流れ

### 1. ブランチを作る

`main`を最新化してから、作業用ブランチを切ります。

```powershell
git checkout main
git pull origin main
git checkout -b feature/add-multiply
```

### 2. 変更してコミットする

コミット前に必ず `git status`(何が変わったか)と `git diff`(具体的な差分)
を確認する習慣をつけます。

```powershell
git status
git diff
git add calc.py
git commit -m "calc.pyにmultiply関数を追加"
```

### 3. ブランチをpushしてPRを作る

```powershell
git push -u origin feature/add-multiply
```

pushすると、GitHubがPR作成用のURLを表示してくれます
(`https://github.com/<owner>/<repo>/pull/new/<ブランチ名>`)。
それを開いて「Create pull request」を押すとPRができます。

### 4. レビューしてマージする

PRの「Files changed」タブで変更内容(差分)を確認します。実際のチーム開発では、
ここで他の人がコメントを付けたり、承認(Approve)したりします。

マージ方法は3種類あります。

| 方式 | 説明 | 使いどころ |
|---|---|---|
| **Create a merge commit**(既定) | マージ専用コミットを作り、ブランチの履歴をそのまま残す | 履歴の透明性を重視する場合 |
| **Squash and merge** | ブランチの全コミットを1つにまとめてからmainに追加 | 1機能=1コミットで履歴を読みやすくしたい場合(個人開発でよく使う) |
| **Rebase and merge** | マージコミットを作らず、コミットをそのままmainの先端に積む | 履歴を一直線に保ちたい場合 |

### 5. 後片付けをする

マージ後、ローカルの`main`はまだ古いままなので更新し、不要になった
ブランチ(ローカル・リモート両方)を削除します。

```powershell
git checkout main
git pull origin main              # Fast-forwardでマージ内容が反映される
git branch -d feature/add-multiply           # ローカルブランチを削除
git push origin --delete feature/add-multiply # リモートブランチを削除
git fetch --prune                             # 参照の掃除
```

## コマンド早見表

```
git checkout -b feature/xxx    # 作業用ブランチを作る
   ↓ 変更・git add・git commit
git push -u origin feature/xxx # ブランチをリモートへ
   ↓
GitHubでPR作成 → レビュー → マージ
   ↓
git checkout main              # 手元をmainに戻す
git pull origin main           # 最新化(Fast-forward)
git branch -d feature/xxx      # ローカルブランチ削除
git push origin --delete feature/xxx  # リモートブランチ削除
```

## もう一周練習する

`subtract`を`divide`に置き換える、`multiply`にエラー処理を足すなど、
別の変更で同じ流れをもう一度やってみると定着しやすいです。
