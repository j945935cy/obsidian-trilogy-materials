---
tags: [技術, 實作]
created: 2026-09-21
---

# 實作-SQLite 全文搜尋設定

> 實作筆記:記錄「怎麼做」的步驟,下次直接照抄。

## 需求

- 讓 10 萬筆文件能用關鍵字快速搜尋

## 做法

1. 建 FTS5 虛擬表:
   ```
   CREATE VIRTUAL TABLE docs_fts USING fts5(title, body);
   ```
2. 用 trigger 同步原始表與 FTS 表
3. 查詢用 `MATCH` 語法,配合 `snippet()` 顯示關鍵字上下文

## 坑

- 中文字分詞需另裝分詞器,否則「知識管理」會被切碎 → 見 [[坑-SQLite 併發寫入鎖|踩坑紀錄]]

## 相關

- [[資料庫 MOC]]
- [[索引(Index)]]