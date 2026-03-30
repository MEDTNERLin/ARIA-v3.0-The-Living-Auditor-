# ARIA v3 - Rainfall Impact Assessment

## 專案概述

ARIA v3 是一個動態雨量影響評估系統，整合即時/歷史雨量資料與避難所空間資料，提供風險分級與視覺化分析。

## 檔案說明

- **`ARIA_v3_Fungwong.html`** - Folium 互動地圖（宜蘭縣和花蓮縣專區）
- **`ARIA_Report.txt`** - 分析報告摘要
- **`README.md`** - 本檔案，記錄技術問題與解決方案

---

## 🎯 座標系統問題解決日誌

### 問題 1：地圖標示地點散布全球

**症狀：**
- Folium 地圖上的雨量站和避難所標記點分散在全球各地
- 地圖中心點不正確，無法正確顯示台灣區域

**根本原因：**
- 分析過程使用 EPSG:3826 (TWD97) 坐標系統
- 但直接將 TWD97 坐標傳給 Folium（需要 WGS84）
- Folium 無法正確解析 TWD97 坐標，導致位置錯誤

**解決方案：**
```python
# 在視覺化前轉換坐標系統
rainfall_wgs84 = rainfall_gdf.to_crs('EPSG:4326')  # TWD97 → WGS84
affected_shelters_wgs84 = affected_shelters.to_crs('EPSG:4326')
```

**關鍵流程：**
```
原始資料 (WGS84) → 分析 (TWD97) → 視覺化 (WGS84)
     ↓              ↓           ↓
  EPSG:4326    EPSG:3826    EPSG:4326
```

---

### 問題 2：Folium 經緯度順序錯誤

**症狀：**
- 地圖標記位置仍然偏移
- 熱力圖顯示區域不正確

**根本原因：**
- Folium 要求 `[latitude, longitude]` 順序
- 但程式碼中混用了不同的經緯度順序

**解決方案：**
```python
# 正確的 Folium 坐標順序
lat = station.geometry.y  # 緯度
lon = station.geometry.x  # 經度

# Folium 標記
folium.CircleMarker(location=[lat, lon], ...)
folium.Marker(location=[lat, lon], ...)

# 熱力圖資料格式
heat_data = [[lat, lon, rainfall_value], ...]
```

---

### 問題 3：縣市篩選邏輯錯誤

**症狀：**
- 要求顯示宜蘭縣和花蓮縣，但篩選結果為 0 個站點
- 無法正確聚焦在目標區域

**根本原因：**
- 雨量站名稱中不包含縣市資訊（如"蘇澳"、"五結"）
- 使用字串匹配無法篩選到正確站點

**解決方案：**
```python
# 使用座標邊界篩選而非名稱匹配
# 宜蘭縣: 24.6-25.3°N, 121.7-122.0°E
# 花蓮縣: 23.0-24.2°N, 121.3-121.8°E

coord_mask = (
    (rainfall_wgs84.geometry.y >= lat_min) & 
    (rainfall_wgs84.geometry.y <= lat_max) &
    (rainfall_wgs84.geometry.x >= lon_min) & 
    (rainfall_wgs84.geometry.x <= lon_max)
)
rainfall_filtered = rainfall_wgs84[coord_mask]
```

---

### 問題 4：Python 字串格式化錯誤

**症狀：**
```
Invalid format specifier '.1f if len(rainfall_filtered) > 0 else 0' 
for object of type 'float'
```

**根本原因：**
- 在 f-string 中使用複雜的條件表達式
- Python 不支援在格式化字串中直接使用複雜邏輯

**解決方案：**
```python
# 錯誤寫法
f"{max_value:.1f if len(data) > 0 else 0}"

# 正確寫法
max_rainfall = rainfall_filtered['hourly_rain'].max() if len(rainfall_filtered) > 0 else 0.0
f"{max_rainfall:.1f}"
```

---

## 📊 CRS 檢查清單

### 分析階段 (EPSG:3826)
- ✅ Buffer 創建：`buffer(5000)` = 5km（正確）
- ✅ 空間連接：雨量站與避難所使用相同 CRS
- ✅ 距離計算：使用公尺單位

### 視覺化階段 (EPSG:4326)
- ✅ Folium 地圖：轉換為 WGS84 坐標
- ✅ 坐標順序：`[latitude, longitude]`
- ✅ 熱力圖：正確的 `[lat, lon, weight]` 格式

### 資料一致性
- ✅ 原始雨量資料：WGS84 (EPSG:4326)
- ✅ 避難所 CSV：WGS84 (EPSG:4326)
- ✅ 分析計算：TWD97 (EPSG:3826)
- ✅ 視覺化輸出：WGS84 (EPSG:4326)

---

## 🛠️ 技術要點總結

### Buffer 單位陷阱
```python
# EPSG:3826 (TWD97) - 正確
buffer_radius_m = 5 * 1000  # 5km = 5000m
gdf.geometry.buffer(buffer_radius_m)

# EPSG:4326 (WGS84) - 錯誤！
gdf.geometry.buffer(5000)  # 5000度 ≈ 地球半圈
```

### CWA API 座標陷阱
```python
# CWA API 回傳兩組座標
coords = station['GeoInfo']['Coordinates']
# [0] = TWD67 (舊坐標系)
# [1] = WGS84 (新坐標系，正確選擇)

# Simulation JSON 只有一組 WGS84
coords = station['GeoInfo']['Coordinates'][0]
```

### Folium 最佳實踐
```python
# 1. 坐標轉換
gdf_wgs84 = gdf_twd97.to_crs('EPSG:4326')

# 2. 正確的坐標順序
for idx, row in gdf_wgs84.iterrows():
    lat = row.geometry.y  # 緯度
    lon = row.geometry.x  # 經度
    folium.Marker(location=[lat, lon])

# 3. 熱力圖資料格式
heat_data = [[lat, lon, intensity], ...]
```

---

## 📈 分析結果

### 鳳凰颱風 (2025/11/01)
- **總雨量站**：1256 個
- **最大時雨量**：130.5 mm/hr (蘇澳站)
- **危險站點**：2 個 CRITICAL、5 個 URGENT
- **受影響避難所**：25,668 個
- **高風險避難所**：86 個 CRITICAL

### 重災區域
- **宜蘭縣蘇澳鎮**：最大雨量 130.5 mm/hr
- **影響避難所**：南安國中、永樂國小、永樂社區活動中心等

---

## 🔧 系統架構

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   資料來源      │    │    分析處理      │    │   視覺化輸出    │
├─────────────────┤    ├──────────────────┤    ├─────────────────┤
│ • CWA API      │───▶│ • CRS 轉換       │───▶│ • Folium 地圖   │
│ • Simulation JSON│    │ • Buffer 分析    │    │ • 熱力圖       │
│ • 避難所 CSV    │    │ • 空間連接       │    │ • 風險分級顯示  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
       EPSG:4326              EPSG:3826              EPSG:4326
```

---

*最後更新：2026-03-30 21:52*  
*AI 診斷工具：Cascade*
