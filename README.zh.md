# Machine Code Website

## AI 直接幫你把網站寫成一個機器碼檔案，沒有任何技術選擇、沒有原始碼。

[English](README.md)

## Usage

網頁內容先寫在 `CONTENT.md`，直接請 AI 用 x86-64 機器碼寫進 ELF 執行檔來做網站，再用容器部署到 Vercel。沒有原始碼、高階語言、組合語言、編譯器、組譯器、反組譯器、連結器或版本管理。檔案是機器碼，人類無法閱讀，也無法維護。

## Prompt

```text
依 CONTENT.md 做網站。
直接把 x86-64 機器碼寫進 ELF 檔 website，聽 0.0.0.0:80。
不要寫原始碼。不要用編譯器、組譯器、連結器或反組譯器。
可以用腳本計算位移、組 ELF header、寫出 website。
不要測試，直接部署。
同一目錄放這個 Dockerfile：

FROM scratch
COPY --chmod=755 website /website
EXPOSE 80
ENTRYPOINT ["/website"]

Vercel 部署兩個檔案就好：
├── Dockerfile
└── website

部署
vercel deploy --prod
```
