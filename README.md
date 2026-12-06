# claude-tools

Claude Code 用の個人プラグイン・マーケットプレイス。道具はここに集約し、各リポジトリからは `.claude/settings.json` の設定だけで参照・有効化する。

## 使い方

使いたいリポジトリの `.claude/settings.json` に次を書く（必要なプラグインだけ `true` にする）。

```json
{
  "extraKnownMarketplaces": {
    "claude-tools": {
      "source": { "source": "github", "repo": "akki-52819/claude-tools" }
    }
  },
  "enabledPlugins": {
    "ponytail@claude-tools": true,
    "lemo-opuscar@claude-tools": true,
    "skillspector@claude-tools": true
  }
}
```

そのリポジトリでフォルダを信頼すると、Claude Code がマーケットプレイスの追加とプラグインのインストールを促す。手動なら `/plugin marketplace add akki-52819/claude-tools` → `/plugin install <name>@claude-tools`。

外部プラグインは、中身を確認したコミット（`sha`）に固定している。更新するときは上流の差分を読んでから `.claude-plugin/marketplace.json` の `sha` を書き換える。

## 収録プラグイン

| 名前 | 配布元（公式） | 固定コミット | フック | 外部通信 |
|---|---|---|---|---|
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ebd8654`（v5.3.3） | あり（3種＋mod） | 既定なし。webhook を設定した場合のみ |
| `lemo-opuscar` | [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | `439b98a` | なし | スキル実行時に git clone / npm / pip |
| `skillspector` | [NVIDIA/skillspector](https://github.com/NVIDIA/skillspector) | `9af0123` | なし | 既定なし（`--no-llm`）。LLM 分析を選んだ場合のみ |

### ponytail

- **何をするもの**: 「最小・最短で動く実装」を強制するプロンプトフレームワーク（YAGNI、標準ライブラリ優先、頼まれていない抽象化をしない）。モードは `lite` / `full` / `ultra` / `off`（`/ponytail` で切替）。スキル: `ponytail`, `ponytail-review`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`。
- **導入方法**: `ponytail@claude-tools` を有効化。上流のプラグインマニフェスト（`.claude-plugin/plugin.json`）をそのまま使う。フックは `node` で動くため Node.js が PATH に必要。
- **有効化で実行されるもの**:
  - `SessionStart` フック: `~/.claude/.ponytail-active` にモードを書き、ルールをセッションの隠しコンテキストに入れる。`git ls-files` 等でプロジェクトの関数・クラス一覧（コードマップ）を作って添える。
  - `SubagentStart` フック: サブエージェントにも同じルールを渡す。
  - `UserPromptSubmit` フック: `/ponytail ...` の入力を見てモードを切り替える。`/ponytail band import` のときは過去セッションのトランスクリプトを読んで集計するプロセスをバックグラウンドで起動する。
  - mod（`hooks/band/register.tsx`）: 毎ターン後、コスト・ターン数・トークン等の行を `~/.config/ponytail/band/<project>.csv` に書き、`board.html` を生成する（userConfig `ledger` で無効化可）。
  - **外部通信**: 既定ではなし。userConfig の `webhookUrl` を設定したときだけ、毎ターン後にその URL へ行データ（`sendNames` が true ならタスク名も）を POST する。

### lemo-opuscar

- **何をするもの**: 動画生成モデルを使わず、エージェントがコードで作画・作曲・ミックスして短編映像を作るスキル（多数の「コード描画スタイル」から選ぶ）。`/lemo-opuscar:lemo-opuscar` 単体でガイド付きメニュー。
- **導入方法**: `lemo-opuscar@claude-tools` を有効化。上流リポジトリの `plugin/` サブディレクトリ（上流のマーケットプレイスが指しているもの）を `git-subdir` で参照する。描画には Node 20+、ffmpeg 7+、Python 3.11+（または uv）が必要。
- **有効化で実行されるもの**:
  - フック・MCP サーバーはなし。有効化しただけでは何も実行されない。
  - **スキルを使ったとき**、スキルの指示に従い `scripts/setup.sh` が実行される: 上流の `main` ブランチを `~/lemo-opuscar`（`LEMO_OPUSCAR_HOME` で変更可）へ `git clone`（2回目以降は `fetch` + `reset --hard`）、`setup.sh deps` で npm / pip パッケージをインストールする。
  - **注意**: このライブラリの取得は上流 `main` の最新に追従するため、ここで固定したコミットとは別物になる。
- **ライセンス**: コードは MIT、ドキュメント・プロンプト類は CC BY-NC 4.0（非商用）。

### skillspector

- **何をするもの**: NVIDIA SkillSpector（エージェント用スキルのセキュリティスキャナ）を使い、スキルを導入前にレビューする `skill-inspector` スキル。静的スキャン結果とソースの読解を合わせて `APPROVE` / `CAUTION` / `REJECT` を判定する。
- **導入方法**: `skillspector@claude-tools` を有効化。**上流はプラグインマニフェストを配布していない**ため、このマーケットプレイス側で `strict: false` とし、上流リポジトリの `skills/` だけを読み込むラッパーとして定義している。スキャナ本体の CLI は別途インストールが必要（Python 3.12+）:
  ```bash
  uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git
  ```
  CLI がない場合、スキルはその旨を伝えて手作業のソースレビューに切り替える。MCP サーバーとして使いたい場合は上流 README の `claude mcp add skillspector -- skillspector mcp` を参照（このエントリには含めていない）。
- **有効化で実行されるもの**:
  - フック・MCP サーバーはなし。有効化しただけでは何も実行されない。
  - スキル使用時に `skillspector scan <対象> --no-llm` を実行（読み取り専用のコマンドで対象を調べ、対象のスクリプトは実行しない方針）。
  - **外部通信**: 既定（`--no-llm`）ではなし。対象が Git URL のときはその取得のみ。LLM 分析を明示的に頼んだ場合のみ、設定したプロバイダ（NVIDIA / Anthropic / ローカル CLI など）へ送信する。

## 追加しなかったもの

| 名前 | 公式の配布元 | 追加しなかった理由 |
|---|---|---|
| FreeLLMAPI | [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)（確認済み） | Claude Code プラグインではなく、複数の無料 LLM プロバイダを1つの OpenAI 互換エンドポイントに束ねる自前ホストのサーバー（Node.js / Docker）。プラグインマニフェストもスキルもなく、マーケットプレイスのエントリにできない。使うなら上流 README に従ってサーバーとして立てる。 |
| Agent Reach | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)（確認済み） | 配布形態が uv でインストールする CLI（`agent-reach`）で、その CLI が自分でスキルを `~/.claude/skills/agent-reach` に書き込む方式。リポジトリ内の `SKILL.md` は `{{VERSION}}` を含むテンプレートで、そのままプラグインとして読ませると上流の想定と異なる。Claude Code 用のプラグイン / マーケットプレイスは公式に提供されていない。使うなら上流の [docs/install.md](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md) に従う（`uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip`。PyPI の同名パッケージは別物と上流が注意している）。 |

## 構成

```
.claude-plugin/marketplace.json   マーケットプレイス定義
README.md                         このファイル
```

`claude plugin validate .` で定義を検証できる。
