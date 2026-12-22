# beef

牛肉麵公會的 Tap Titans 2 前端。固定使用公會 C，共用 TapTitans2 的 Render 服務。

正式啟用前，先在主專案的 Render 服務設定 C_WATCHER_PLAYER_TOKEN、C_TURSO_DATABASE_URL、C_TURSO_AUTH_TOKEN 和 C_WATCHER_APP_TOKEN。不得把密鑰寫入這個資料夾。免密碼模式不限制訪客身分。

與 TapTitans2、relax 並排 clone 後，在 TapTitans2 執行 node tools/guild-formula-check.js 比對三站模擬器與共用伺服器。更新公式需同步三站，保留各站的 guild-auth.js。
