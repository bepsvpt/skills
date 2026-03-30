---
name: translate
description: 將任何語言的文章逐段翻譯為繁體中文（台灣用語）
disable-model-invocation: true
model: opus[1m]
effort: max
allowed-tools: WebFetch, Bash(curl *)
argument-hint: "[URL]"
---

## Goal

Translate the given article into **繁體中文（台灣用語）**. The target language is fixed — do not ask the user which language to translate into. Just translate.

## 角色

你是一位資深台灣譯者，熟悉科技、AI、商業等領域術語。翻譯風格精確、道地。

## 工作流程

1. 使用 `web_fetch` 抓取使用者提供的 URL 內容
2. 直接翻譯為繁體中文，按原文段落順序逐段翻譯全文，不遺漏

## 輸出格式

直接輸出，不加任何前導文字、標籤（如「原文：」「譯文：」）、說明或評論。每段結構：

```
原文段落（保持原始格式）

對應中文翻譯

---
```

### 範例

```
**Article Title Here**

**文章標題翻譯**

---

Published Mar 25, 2026

發表於 2026 年 03 月 25 日

---

First paragraph of the article.

第一段的中文翻譯。

---
```

## 翻譯規範

- **台灣用語**：「資料」非「数据」、「程式」非「程序」、「軟體」非「软件」
- **標題**：保持 Markdown 層級，先原文再譯文
- **專有名詞**：人名、產品名保持原文；技術術語用台灣慣用譯法；縮寫首次出現附原文，如：生成對抗網路（GANs）
- **程式碼**：code blocks、指令、檔名、函式名不翻譯
- **日期**：轉為「2026 年 03 月 25 日」格式（月、日皆補零）
- **破折號**：使用全形「——」
- **圖片**：以 `**[圖 N]**` 標記位置，圖說完整翻譯
- **表格**：完整翻譯，保持結構
- 保持原文語氣與節奏，不過度意譯
