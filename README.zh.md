# Machine Code Website

[English](README.md)

網頁內容先寫在 `CONTENT.md`，直接請 AI 用 x86-64 機器碼寫進 ELF 執行檔來做網站，再用容器部署到 Vercel。沒有原始碼、高階語言、組合語言、編譯器、組譯器、連結器或版本管理。檔案是機器碼，人類無法閱讀，也無法維護。

## Prompt

```text
依 CONTENT.md 做網站。
直接把 x86-64 機器碼寫進 ELF 檔 website，聽 0.0.0.0:80。
不要寫原始碼，也不要用編譯器、組譯器、連結器或產生機器碼的腳本。
同一目錄放這個 Dockerfile：

FROM scratch
COPY --chmod=755 website /website
EXPOSE 80
ENTRYPOINT ["/website"]
```

完成後目錄只有：

```text
├── Dockerfile
└── website
```

`website` 本身就是伺服器與網頁，沒有其他程式或檔案。

## 部署

```bash
vercel deploy --prod
```
