 1. 環境変数設定（API Key）

 ### Alibaba Cloud Model Studio (Qwen) の場合

 ```bash
   # ~/.zshrc または ~/.bashrc に追加

   # Alibaba Cloud Model Studio API Key
   export DASHSCOPE_API_KEY="sk-xxxxxxxxxx xxxxxx"

   # OpenCode用のモデル設定
   export OPENCODE_DEFAULT_MODEL="qwen-cod er-plus"
   export OPENCODE_HIGH_EFFORT_MODEL="qwen -coder-max"
   export REVIEW_MODEL_OPENCODE="qwen-code r-plus"
 ```

 ### その他のプロバイダーの場合

 ```bash
   # OpenAI (Codex用)
   export OPENAI_API_KEY="sk-xxxxxxxx"

   # Anthropic (Claude Code用)
   export ANTHROPIC_API_KEY="sk-ant-xxxxxx xx"

   # Google (Gemini Review用)
   export GOOGLE_API_KEY="AIza-xxxxxxxx"
 ```

 ### 設定の反映

 ```bash
   # 設定を即座に反映
   source ~/.zshrc  # または source ~/.bashrc

   # 確認
   echo $DASHSCOPE_API_KEY


---

2. Cron設定（監視の自動化）

 ### 設定スクリプトを実行

 ```bash
   cd /Users/kzinmr/.openclaw/workspace

   # Cronジョブをインストール
   ./scripts/setup-cron.sh --install
 ```

 ### 手動で設定する場合

 ```bash
   # crontabを開く
   crontab -e

   # 以下を追加（10分ごとに監視、毎日2時にクリーンアップ）
   */10 * * * * /Users/kzinmr/.openclaw/workspace/scripts/monitor-agents.sh
 --json >> ~/.agent-swarm/logs/monitor.log 2>&1
   0 2 * * * /Users/kzinmr/.openclaw/workspace/scripts/cleanup.sh >>
 ~/.agent-swarm/logs/cleanup.log 2>&1
 ```

 ### Cronの確認

 ```bash
   # インストール済みCronを確認
   ./scripts/setup-cron.sh --show

   # または直接
   crontab -l
 ```

 ### ログの確認

 ```bash
   # 監視ログ
   tail -f ~/.agent-swarm/logs/monitor.log

   # クリーンアップログ
   tail -f ~/.agent-swarm/logs/cleanup.log
 ```

 ### Cronのアンインストール

 ```bash
   ./scripts/setup-cron.sh --uninstall