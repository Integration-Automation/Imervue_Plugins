# 測試覆蓋度：Imervue_Plugins

測量日期：2026-10-28。數字來自這台 Windows 機器上的一次實測，不是估計，也不是只數檔案。

| 項目 | 內容 |
|---|---|
| 直譯器 | 3.14.4 |
| 直譯器說明 | 沒有測試可執行。敘述數用 coverage 的剖析器數，執行到的行數是 0。 |
| 工具 | coverage 7.15.0，`coverage run --branch` |
| 測量範圍 | `plugins`、`languages` |
| 測試路徑 | 無 |
| 命令 | 沒有測試命令。只數了原始碼敘述。 |
| 敘述覆蓋 | 0.0%（0 / 6866） |
| 分支覆蓋 | 0.0%（0 / 7676） |
| 測試結果 | 沒有測試可執行。 |
| 耗時 | 0 秒 |

敘述覆蓋是執行到的敘述數除以全部敘述數。分支覆蓋是執行到的分支數除以全部分支數。兩者分開算，沒有把分支混進敘述百分比。

## 這次怎麼量

儲存庫沒有測試。敘述數是 coverage 剖析器數出來的，沒有任何測試執行這些檔案，所以覆蓋度是 0%。

## 未執行的較大檔案

沒有測試，下面這些檔案的敘述一行都沒有跑到。表裡是敘述數較多的檔案。

| 檔案 | 敘述數 |
|---|---:|
| `plugins/safety_review/_dialogs.py` | 601 |
| `plugins/ai_background_remover/ai_background_remover.py` | 467 |
| `plugins/safety_review/_manual_dialog.py` | 342 |
| `plugins/object_splitter/object_splitter.py` | 306 |
| `plugins/safety_review/_workers.py` | 301 |
| `plugins/ai_object_remove/ai_object_remove_plugin.py` | 275 |
| `plugins/video_source/video_source_plugin.py` | 231 |
| `plugins/safety_review/_runner.py` | 196 |
| `plugins/safety_review/_detection.py` | 191 |
| `plugins/cloud_share/cloud_share_plugin.py` | 166 |
| `plugins/pet_integrations/webhook_server.py` | 154 |
| `plugins/pet_integrations/twitch_chat_hook.py` | 145 |
