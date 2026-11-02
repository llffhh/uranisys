# Uranisys — 公司介紹頁

`index.html` 是 `bd-onepager-lite.html` 的原樣複本（未修改），
給 WhatsApp Business 個人檔案的「網站」欄位使用。

網址：https://llffhh.github.io/uranisys/

## 更新內容

改 `bd-onepager-lite.html` 之後，複製過去再推上去：

    cp bd-onepager-lite.html index.html
    git add index.html && git commit -m "Update page" && git push

## 之後換成自有網域

1. 在這個資料夾建立 `CNAME`，內容寫網域，例如 `uranisys.com`
2. DNS 加 CNAME 記錄指向 `llffhh.github.io`
3. 推上去後到 repo Settings → Pages 勾選 Enforce HTTPS
4. 舊網址會自動轉址到新網域，WhatsApp 上的連結不會斷

## 網址結構（重要）

- `/bd/`　　正式頁面（英文，預設語言），`/bd/zh/` 簡體中文
- `/bd/bm/`　BM 版，已從語言切換列隱藏，網址仍可直接開啟
- `/bd/en/`　舊英文網址，自動轉址到 `/bd/`
- `/bd/tw/`　繁體中文版，只在頁尾放連結，不進語言切換列
- `/`　　　首頁，內容與 `/bd/` 相同（英文，canonical 指向 `/bd/`）

名片上的 QR code 指向 `https://www.uranisys.com/bd`。

日後若改用 WordPress 或其他平台重做官網，**必須在新平台重建 `/bd`**
（建立一個網址為 bd 的頁面，或設一個轉址），否則已印出的名片會失效。

### 重建方式

改 `bd-onepager-lite.html` 之後，跑 `build_i18n.py`（OUT_DIR 設成 `bd`），
四個語言版本會一起重建。
注意：預設語言已改為英文，英文版輸出到 `bd/`、BM 版輸出到 `bd/bm/`，
`bd/en/` 只保留轉址頁，腳本需照此調整。
