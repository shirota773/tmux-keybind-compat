# tmux-keybind-compat

tmux のキーバインドを、環境ごとの端末差を吸収して**どこでも同じ操作感**にするための設定パッケージ。

対象環境:

- Windows Terminal + WSL
- VSCode (Windows) の統合ターミナル + WSL
- VSCode / Antigravity など VSCode 系エディタ (macOS)
- iTerm2 / Terminal.app (macOS)

## 問題

同じ tmux.conf を使っていても、端末側の事情でキーが tmux まで届かない:

| 環境 | 何が起きるか |
|---|---|
| Windows Terminal | `Alt+←→` が WT 自身のペインフォーカス移動に奪われる |
| VSCode (Windows) | `Alt+英字` がメニューのニーモニック (Alt+H=ヘルプ等) に奪われる。`Alt+矢印` が VSCode のペイン移動に奪われる。`Ctrl+F` がターミナル検索に奪われる (prefix を Ctrl+F にしていると致命的) |
| macOS 全般 | Option が Meta にならず、`Option+h` が `˙` 等の特殊文字入力になる |

## 方針 — 2段構え

1. **tmux 側の保険**: Alt 系バインドをすべて `prefix + 同じキー` でも使えるように複製する。端末が未設定でも操作体系は共通のまま
2. **端末側の設定**: Alt キーを tmux まで素通しさせる (環境別スニペット)

`prefix` 経由の操作 (`w` `s` `c` `$` や分割キーなど) はどの端末でも奪われないため、そのまま全環境共通で使える。唯一の例外は Windows VSCode の `Ctrl+F` で、これも本パッケージの設定で解決する。

## キーマップ

| 操作 | Alt (prefix 不要) | prefix 側の保険 |
|---|---|---|
| 前後のウィンドウ | `M-←` / `M-→`, `M-u` / `M-i` | `prefix u` / `i` (連打可) |
| セッション巡回 | `M-y` / `M-o`, `S-↑` / `S-↓` | `prefix y` / `o` (連打可) |
| ペイン移動 | `M-h/j/k/l` | `prefix ↑↓←→` (tmux デフォルト) |

※ tmux デフォルトの `prefix i` (ペイン情報表示) と `prefix o` (ペイン巡回) を上書きする。

## インストール

### 1. tmux (全環境共通)

```sh
git clone https://github.com/shirota773/tmux-keybind-compat.git ~/tmux-keybind-compat
```

tmux.conf に追記:

```tmux
source-file ~/tmux-keybind-compat/tmux/keybind-compat.conf
```

セッション巡回を「ステータスバーの表示順 (作成順)」にしたい場合は、同梱スクリプトを PATH に置く (無ければ標準の名前順 `switch-client` に自動フォールバック):

```sh
mkdir -p ~/.local/bin
ln -s ~/tmux-keybind-compat/tmux/scripts/tmux-session-cycle ~/.local/bin/
```

反映: `tmux source-file ~/.config/tmux/tmux.conf` または tmux サーバー再起動。

### 2. VSCode (Windows) — WSL ターミナルで tmux を使う場合

[`vscode/settings.windows.jsonc`](vscode/settings.windows.jsonc) の内容をユーザー settings.json にマージ:

- `window.enableMenuBarMnemonics: false` — `Alt+英字` をメニューに奪わせない
- `window.customMenuBarAltFocus: false` — Alt 単押しでメニューにフォーカスさせない
- `terminal.integrated.commandsToSkipShell` — `Ctrl+F` / `Alt+矢印` をシェル (tmux) へ渡す

### 3. VSCode / Antigravity (macOS)

[`vscode/settings.mac.jsonc`](vscode/settings.mac.jsonc) の内容をユーザー settings.json にマージ:

- `terminal.integrated.macOptionIsMeta: true` — Option を Meta (Alt) として送る

### 4. Windows Terminal

[`windows-terminal/actions.jsonc`](windows-terminal/actions.jsonc) の内容を settings.json の `"actions"` 配列に追記 (設定 UI 左下の「JSON ファイルを開く」)。`Alt+矢印` の横取りを解除する。

### 5. macOS ネイティブターミナル (GUI 設定のみ)

| アプリ | 設定 |
|---|---|
| iTerm2 | Settings → Profiles → Keys → General → Left Option key を `Esc+` |
| Terminal.app | 設定 → プロファイル → キーボード → 「メタキーとして Option キーを使用」に✓ |

## 補足

- **Esc+ 方式の Meta について**: macOS 端末の「Option を Esc+ として送る」設定でも tmux は Meta として解釈する。vim 併用時は tmux.conf で `set -sg escape-time 10` 程度にしておくと Esc の反応遅延がない
- **`detach-on-destroy off`** を同梱している。セッションを kill してもクライアントが tmux の外に放り出されず、隣のセッションへ移る (セッション巡回運用とセットで快適)
- 対応バージョン: tmux 3.0+

## License

MIT
