# bob-hub

Personal landing page for Bob — HK indie developer.

## Deploy to GitHub Pages

```
# 1. 喺 GitHub 開新 public repo 叫 boboctest.github.io
# 2. 喺呢個 folder:
git init
git add .
git commit -m "init: Bob landing page + privacy + terms"
git branch -M main
git remote add origin https://github.com/boboctest/boboctest.github.io.git
git push -u origin main

# 3. boboctest.github.io 呢個 repo 預設自動 enable GitHub Pages
#    (如果無, Settings → Pages → Source: main / root → Save)
# 4. 約 1-2 分鐘後即可 visit:
#    https://boboctest.github.io/
```

## 將來換 custom domain

1. 喺 root 加 `CNAME` 檔案,內容 = 你個 domain(例如 `bob.hk`)
2. domain 注冊商 DNS:
   - A 記錄 → `185.199.108.153` `185.199.109.153` `185.199.110.153` `185.199.111.153`
   - 或者 CNAME → `boboctest.github.io`
3. GitHub Pages settings 填埋個 domain + 勾 "Enforce HTTPS"

## 改嘢

純 HTML + Tailwind CDN,直接改 `index.html` 即可,無 build step。

## 連返 hklc2026.com footer

Hub 上線後,喺主項目嘅 index.html footer 加:
```html
<footer>由 Bob 開發 · <a href="https://boboctest.github.io/" target="_blank">主頁</a></footer>
```
