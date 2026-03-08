 Discord連携を進めます。まずOpenClawの現在の設定を
 確認します。現在のOpenClawの状態を確認しました。Di
 scordチャネルはまだ設定されていません。

 Discord連携に必要な情報

 ### 1. Discord Bot作成に必要なもの

 Discord Developer Portal で取得:
 - Bot Token - ボットの認証トークン
 - Application ID - アプリケーションID
 - Public Key (オプション) - インタラクション用

 ### 2. サーバー情報

 以下を教えてください：

 | 項目 | 説明 | 取得方法 |
 |---------|
 | Server ID (Guild ID) | DiscordサーバーのID | サーバー設定 → ウィジェット →
 サーバーID |
 | Channel ID | エージェントと通信するチャネルID | チャネル右クリック →
 IDをコピー |

 ### 3. 必要な権限

 Botに付与する権限：
 - ✅ Send Messages
 - ✅ Embed Links
 - ✅ Use Slash Commands
 - ✅ Read Message History
 - ✅ View Channels

 ### 4. 設定手順

 ``
 1. Discord Developer Portal (https://discord.com/developers/applications)
 → New Application → 名前入力 (例: "Agent Swarm Bot")
 2. Bot タブ → Add Bot
 → Token をコピー
 3. OAuth2 → URL Generator
 → scopes: bot, applications.commands
 → permissions: 上記の権限を選択
 → 生成されたURLでサーバーに招待
 4. Server ID と Channel ID を取得
 ``

 ────────────────────────────────────────────────────────────────────────────────

 次のステップ:

 1. 上記の手順でDiscord Botを作成・招待
 2. Bot Token, Server ID, Channel ID を教えてください
 3. OpenClawの設定ファイルに追加します

 Discord Botを作成済みの場合は、TokenとIDを教えてください。


---

Next Steps for Discord Integration:

 1. Discord bot setup - Create command handlers for:
     - /spawn <task> - Start new agent
     - /status [task-id] - Check progress
     - /steer <task-id> <message> - Redirect agent
     - /list - Show all active tasks
     - /kill <task-id> - Stop agent
     - /review <pr-number> - Run reviews
 2. Notification handlers for:
     - PR ready for review
     - CI passed/failed
     - Agent errors
     - Task completed