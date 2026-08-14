# QuickAdd 設定說明

> 對應第二本《做中學》第 9 章。啟用 QuickAdd 後,按 `Ctrl/Cmd + Q` 跳出選單,即可用模板快速建立筆記。

## 安裝

1. 設定 → 社群外掛 → 關閉安全模式 → 瀏覽並安裝 **QuickAdd**
2. 啟用後,到 QuickAdd 設定新增一個 Macro(例如「建立筆記」)

## 五個 Template Choice(對應五個模板)

| 選單名稱 | 模板檔案 | 建立位置 |
| --- | --- | --- |
| 每日 | `_templates/每日筆記` | `_daily/`(Daily Notes 自動處理) |
| 週回顧 | `_templates/週回顧` | `1-常青/週回顧/` |
| 專案 | `_templates/專案首頁` | `2-專案/`(依專案名稱開資料夾) |
| 會議 | `_templates/會議紀錄` | 當前資料夾 |
| 永久 | `_templates/永久筆記` | `1-常青/` |

## 熱鍵

- 設定 → 熱鍵 → 搜尋「QuickAdd: Run QuickAdd」→ 設為 `Ctrl/Cmd + Q`
- 本範例 Vault 已預設此熱鍵(見 `.obsidian/hotkeys.json`)

## 使用流程

按 `Ctrl/Cmd + Q` → 選單跳出 → 選類型 → 模板自動套用、檔案自動建好 → 填內容。