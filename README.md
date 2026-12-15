# BIM Data Manager

**[開啟線上 Demo](https://erickuo123.github.io/BIM-Data-Management-System-Demo/)** · [試用 SQL 編輯器](https://erickuo123.github.io/BIM-Data-Management-System-Demo/#sql) · [查看資料表關聯](https://erickuo123.github.io/BIM-Data-Management-System-Demo/#schema)

這個繁體中文 BIM 資訊管理展示網站收錄結構、建築與機電三個模擬模型，共 39,582 筆元件。你可以從樓層和類別篩選元件，再用 SQLite 查詢同一批資料，核對數量與工程量。

[![BIM Data Manager 的結構模型總覽，包含六層樓建築示意圖、元件類別分布與明細](./overview.png)](https://erickuo123.github.io/BIM-Data-Management-System-Demo/)

## 試一試，FL1 有幾根結構柱？

1. 開啟線上 Demo，保留預設的結構模型 `Structural.rvt`。
2. 在「模型預覽」選取 `FL1`，再按「元件分布」中的「結構柱」。元件明細會顯示 **520 筆**。
3. 切換到「SQL 查詢」，貼上以下指令並按「執行查詢」。`:model` 代表目前選取的模型 ID。

```sql
SELECT level AS 樓層, COUNT(*) AS 結構柱數量
FROM Elements
WHERE model_id = :model
  AND category = '結構柱'
  AND level = 'FL1'
GROUP BY level;
```

想比較每一層的數量，可以移除 `AND level = 'FL1'` 這一行，再執行一次。

## 其他功能

| 工作區 | 可以完成的操作 |
| --- | --- |
| 模型總覽 | 切換專業模型、旋轉與縮放建築示意圖、按樓層或類別查看分布 |
| 元件管理 | 搜尋編號、檢視元件規格與材質、匯出篩選後的 CSV |
| 圖紙與工程量 | 核對圖號、版次、各樓層的計量項目和單位 |
| 版本紀錄 | 模擬同步檢查，查看新增、修改與刪除數量 |
| SQL 查詢 | 練習跨模型 JOIN、分組統計、CTE 與視窗函數 |
| 資料庫架構 | 查看 SQLite 欄位與關聯，下載獨立的 SQL Server 建表範本 |

## 執行方式與展示範圍

下載儲存庫中的 `index.html` 後，可直接以瀏覽器開啟。網站使用 HTML、CSS、JavaScript 與 Canvas，透過 [sql.js](https://github.com/sql-js/sql.js) 在 Web Worker 中建立記憶體內的 SQLite 資料庫。查詢為唯讀，每次最多顯示 500 筆。

「南港研發中心」為虛構專案。建築幾何、元件、圖紙與工程量都是示例，僅供教學與展示。此版本未讀取實際 RVT 檔，也未連線至 Revit API 或 SQL Server。重新整理後會還原模擬同步紀錄。

## 版本紀錄

[**v1.0 · 2026-12-15**](https://github.com/EricKuo123/BIM-Data-Management-System-Demo/commit/87ceb170e72065277574549d4ce4f0b99289f54d)　首次發布單檔網頁版，提供三種專業模型、元件明細、工程量統計、版本紀錄與 SQL 查詢。
