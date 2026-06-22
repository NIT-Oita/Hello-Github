# Hello-Github
# C言語 GitHub 練習プロジェクト

このリポジトリは、C言語の学習とGit/GitHubの基本操作をマスターするための練習用プロジェクトです。

---

## 📝 習得したステップ (Step-by-Step Exercise)

ローカルでプロジェクトを作成し、GitHubにプッシュするまでの全手順は以下の通りです。

---

### 1. ローカルプロジェクトの初期化

ターミナルでプロジェクトフォルダを開き、Gitリポジトリを初期化しました。

```bash
git init
```

---

### 2. `.gitignore` ファイルの作成

C言語のコンパイル時に生成される不要なファイルをGitHubから除外するため、`.gitignore` を作成し、以下を記述しました。

```plaintext
*.exe
*.o
*.out
```

---

### 3. C言語コードの作成

`hello.c` というファイルを作成し、以下のコードを記述しました。

```c
#include <stdio.h>

int main() {
    printf("Hello, GitHub Community!\n");
    return 0;
}
```

---

### 4. 変更のステージング (Add)

作成したファイル（`hello.c` や `.gitignore`）をGitのステージングエリアに追加しました。

```bash
git add .
```

---

### 5. コミット (Commit)

追加したファイルに変更履歴のメッセージを付けて保存（コミット）しました。

```bash
git commit -m "Initial C project commit"
```

---

### 6. メインブランチの設定 (Branch)

デフォルトのブランチ名を `main` に変更・指定しました。

```bash
git branch -M main
```

---

### 7. リモートリポジトリの紐付け (Remote)

ローカルのリポジトリと、GitHub上に作成した空のリポジトリをリンクさせました。

```bash
git remote add origin https://github.com/あなたのユーザー名/あなたのリポジトリ名.git
```

---

### 8. GitHubへのプッシュ (Push)

ローカルのコードをGitHub上にアップロードしました。

```bash
git push -u origin main
```

---

## 🚀 使い方

このリポジトリをクローンしてローカルで試す場合は、以下のコマンドを実行してください。

```bash
git clone https://github.com/あなたのユーザー名/あなたのリポジトリ名.git
cd あなたのリポジトリ名
gcc hello.c -o hello
./hello
```

---

## 📁 ファイル構成

```
.
├── hello.c        # メインのC言語ソースコード
├── .gitignore     # Gitの追跡対象外ファイルの設定
└── README.md      # プロジェクトの説明ファイル（本ファイル）
```

---

## 🛠️ 使用技術

- **言語**: C言語
- **バージョン管理**: Git / GitHub
