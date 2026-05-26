# Taipei Mobility Atlas — 01 Traffic Safety

台北市交通安全地圖｜十年回顧（民 105–114 / 2016–2025）

互動式單頁地圖儀表板，以警政署 A1 級道路交通事故開放資料為基礎，視覺化呈現台北市十年的死亡事故空間分布、年度趨勢、熱力圖與優先治理路段。

## 線上預覽

GitHub Pages：`https://yunching0513.github.io/taipei-mobility-atlas/`

姊妹專案：
- [Taitung Mobility Atlas](https://github.com/yunching0513/taitung-mobility-atlas) — 台東縣
- [Tainan Mobility Atlas](https://github.com/yunching0513/tainan-mobility-atlas) — 台南市

## 內容概要

- **01 — Decade Overview**：750 人 / 703 件 / 2016–2025
- **02 — Year-over-Year**：年度趨勢、運具組成、行政區 × 年熱力圖、2025 年快照
- **03 — Spatial Distribution**：Leaflet 互動地圖 + 點位/熱力/兩者切換
- **Top Hotspots**：路段聚合的前 10 名危險點，點擊可跳到地圖
- **04 — Headline Finding**：汽車佔 53% 的關鍵發現
- **05 — Breakdown**：行政區、運具、道路類別、光線、24 小時、12 月份切面
- **06 — Notes**：資料來源與年度欄位差異說明

## 主要觀察（十年累計）

台北市與其他縣市截然不同：

- **汽車為主要事故方**佔 **53%**（374 / 703 件）— 機車僅 36%；全台僅有的「非機車主導」縣市之一
- **市區道路** 佔 96% — 治理場域幾乎全在市內路網
- **行人死亡比例 5.4%**（三市最高） — 反映高密度都市的步行暴露
- 行政區累計死亡前五：**士林 102、萬華 79、中山 74、北投 73、大安 70**
- 死亡人數從 2016 年 91 人下降到 2025 年 60 人，**長期下降明確**（2017 異常為 98 人，含多起重大事故）
- 熱點高度集中於**橋頭與聯絡道交叉口**：台北橋、光復橋、中山橋、國道 1 號內湖段 15–17k

## 資料來源

- [內政部警政署 — A1 級交通事故公開資料](https://www.npa.gov.tw/)
- 透過 [政府資料開放平臺 data.gov.tw](https://data.gov.tw/) 取得

A1 定義：造成人員當場或 24 小時內死亡之道路交通事故。

## 資料欄位完整度

| 年度 | Schema | 經緯度 | 完整欄位 |
|---|---|---|---|
| 2016–2017 | 簡式 | ✗ | ✗ |
| 2018–2020 | 完整 | ✓ | ✓ |
| 2021 | 簡式 | ✓ | ✗ |
| 2022–2025 | 完整 | ✓ | ✓ |

## 檔案

```
index.html         # 主頁面（單檔含 CSS + UI + Leaflet + Leaflet.heat）
taipei_a1.js       # 事件級資料與年度彙整
extract_city.py    # 萃取腳本
```

## 設計

Vision Zero Taiwan (VZT) 視覺風格：
- Lime `#C8D400` 為唯一強調色
- Noto Sans TC + Space Grotesk 字體組合
- 大量留白、超細字重對大字號的對比

底圖：CARTO Positron。熱力圖：Leaflet.heat。

## 開發者

吳昀慶 · Designed for 台北市交通安全分析

## 授權

程式碼：MIT。資料：依政府資料開放平臺授權條款。
