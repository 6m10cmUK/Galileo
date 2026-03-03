# Project Galileo Implementation Specification (v0.1)

## 1. Project Overview

**Galileo** は、`git worktree` と `tmux` を高度に統合し、AIによる自律的な開発支援を前提とした次世代の開発環境（エディタ/管理ツール）である。

### Core Concepts

* **Parallel Orbit:** 複数のブランチを `git worktree` で物理的に分離し、独立した環境で並列開発する。
* **Persistent Session:** 各 Worktree に固有の `tmux` セッションを紐付け、エディタを閉じてもプロセス（ビルドやサーバー）を維持する。
* **Observer AI:** `tmux` のバッファ（実行ログ）をAIが監視し、エラー発生時に即座に解決策を提示する。

---

## 2. Technical Stack

* **Language:** Rust (Latest Stable)
* **Async Runtime:** `tokio`
* **Git Library:** `git2` (libgit2 bindings)
* **Process Management:** `std::process::Command` (for `tmux` integration)
* **CLI Parser:** `clap` (v4)
* **Error Handling:** `anyhow`

---

## 3. Core Data Structures

```rust
use std::path::PathBuf;

/// 開発コンテキストの単位「Orbit」
pub struct Orbit {
    pub name: String,           // ブランチ名（例: "feature-auth"）
    pub path: PathBuf,          // Worktreeの絶対パス
    pub tmux_session: String,   // 紐づくtmuxセッション名
}

/// Galileoの全体状態
pub struct GalileoState {
    pub root_repo: PathBuf,     // メインリポジトリのパス
    pub active_orbits: Vec<Orbit>,
}

```

---

## 4. Functional Requirements (Implementation Phases)

### Phase 1: Orbit Logic (Git & Tmux)

1. **`git worktree` 操作:** - 指定したブランチ用の Worktree が存在するか確認。
* なければ `git worktree add <path> <branch>` を実行。


2. **`tmux` 連携:** - Worktree のパスをカレントディレクトリとして `tmux new-session -d -s <session_name>` を実行。
* 既にセッションがある場合は再利用する。



### Phase 2: AI Observer

1. **Log Capture:** - `tmux capture-pane -p -t <session_name>` を実行し、直近の標準出力を取得。
2. **Context Provider:** - 取得したログと、Worktree 内のソースコードを LLM (Cursor Context) に渡す。

### Phase 3: Command Interface (CLI)

* `galileo open <branch>` : Worktree作成、tmux起動、エディタ（Cursor等）でそのディレクトリを開く。
* `galileo list` : 現在稼働中の Orbit（Worktree + tmux）を一覧表示。

---

## 5. Instructions for Cursor (Prompt Snippets)

実装を開始する際、以下のプロンプトを Cursor に入力してください。

> **Prompt 1 (Project Setup):**
> `@spec.md` を読み込んで。Rust プロジェクトを初期化し、`git2` クレートを使用して、指定したブランチ名の `git worktree` が存在するかチェックし、なければ作成する関数を実装して。エラーハンドリングには `anyhow` を使って。

> **Prompt 2 (Tmux Integration):**
> 次に、`std::process::Command` を使って `tmux` セッションを管理するモジュールを作って。`Orbit` 構造体のパスをカレントディレクトリとして新しいセッションを立ち上げる機能と、`capture-pane` でログを取得する機能が必要。

> **Prompt 3 (CLI Entrypoint):**
> `clap` を使って、`galileo open <branch>` コマンドを実装して。実行すると Worktree を作り、tmux セッションを開始し、最後に `cursor <path>` を実行してエディタを開くようにして。