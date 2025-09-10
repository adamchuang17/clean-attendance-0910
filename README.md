# clean-attendance

一頁式清潔人員簽到/簽退系統（可離線運作）。

## 檔案
- `cleaner_checkin_offline_v5.html`：主程式（單一檔案）。

## GitHub Pages 發佈步驟
1. 在 GitHub 建立新 repo（建議名稱：`clean-attendance`）。
2. 上傳本專案兩個檔案：
   - `cleaner_checkin_offline_v5.html`
   - `README.md`（可選）
3. 進入 **Settings → Pages**：
   - Source 選擇 `main` 分支、資料夾選 `/(root)`。
4. 完成後，GitHub Pages 網址類似：
   `https://<你的帳號>.github.io/clean-attendance/cleaner_checkin_offline_v5.html`

## 產生人員專屬網址（給 QR 用）
- 基本：`.../cleaner_checkin_offline_v5.html?staff=C004`
- 管理員在頁面輸入代碼後，選 AM/PM/OT 與 簽到/簽退 即可寫入。

> 註：資料儲存在瀏覽器 LocalStorage；如需備份或集中管理，再告知我做雲端同步版本。
