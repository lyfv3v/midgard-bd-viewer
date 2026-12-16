# Midgard BD 查看器 — Render 免費 Hosting

呢個包係 BD 查看器嘅靜態網站版：`index.html` 已包含短連結（`#b=XXXXXXXX`，經自己 Supabase `save_build` / `get_build`）同舊碼 fallback（官方短碼 / `MSB1.…` 完整碼 / 拖入匯出 HTML）。

## 點解要自己 host？
muse.ai 公開分享版因為要 fetch 外部 Supabase 被擋，短連結用唔到，所以要自己 host 呢份靜態頁。Render 靜態站免費、唔使信用卡。

## 前置（一次過）
先喺 Supabase SQL Editor 貼 `supabase_builds.sql` Run 一次（起 `builds` 表 + `save_build`/`get_build` RPC），短連結先用到。未貼之前，查看器會自動退回完整資料連結，唔會斷。

## 部署步驟（GitHub + Render，免費唔使卡）
1. 解壓呢個 zip。
2. GitHub 開一個新 repo（private 都得），將 `index.html`、`render.yaml`、`README.md` 三個檔 upload 上去（repo 根目錄，唔好入子資料夾）。
3. 去 render.com，用 GitHub 帳號登入（唔使信用卡）。
4. 撳 **New + → Blueprint**，揀啱啱個 repo，Render 會讀 `render.yaml` 自動起一個免費 static site。
5. 撳 **Apply / Deploy**，等佢起好，會畀你一條 `https://midgard-bd-viewer-xxxx.onrender.com` 連結。
6. 開嗰條連結試下：貼 BD 碼或者拖入匯出 HTML，載入後會生成短連結 `https://…onrender.com/#b=XXXXXXXX`，複製畀朋友開就直接睇到成套配置，唔使安裝。

## 之後點用
- 遊戲入面「開啟查看器／複製短連結」掣預設查看器網址如果未改，連結會指去舊地址；將存檔設定 `bd_viewer_url` 填做你 Render 條連結（或者叫 Karina 改補丁預設網址重新打包），撳掣就直接開你自己個查看器出短連結。
- 更新查看器：將新版 `index.html` upload 上 GitHub repo 覆蓋，Render 會自動重新部署，連結唔變。
- 靜態站唔會瞓，隨時開到；BD 資料存喺你自己 Supabase，邊個有短連結先睇到邊套。
