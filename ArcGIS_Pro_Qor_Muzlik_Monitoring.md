# ❄️ ArcGIS Pro — Qor va Muzlik Monitoringi Loyihasi
> ASTER DEM, MODIS NDSI va raster tahlil vositalari yordamida qor chegarasi, muzlik massasi va iqlim o'zgarishini kuzatish.

---

## 📁 LOYIHA STRUKTURASI

```
Qor_Muzlik_Monitoring/
│
├── Data/
│   ├── DEM/               → ASTER GDEM v3 (.tif)
│   ├── MODIS/             → MOD10A1 NDSI tasvirlari
│   ├── Shapefiles/        → Havza va muzlik chegaralari
│   └── Output/            → Tahlil natijalari
│
├── Maps/
│   ├── Qor_Chegara.aprx
│   ├── Muzlik_Massa.aprx
│   ├── Aspect_Tahlil.aprx
│   └── Iqlim_Monitoring.aprx
│
└── Scripts/               → Python / ModelBuilder skriptlar
```

---

## ⚙️ DASTURIY TA'MINOT TALABLARI

| Komponent | Versiya | Izoh |
|-----------|---------|------|
| ArcGIS Pro | 3.x | Asosiy platforma |
| Spatial Analyst | Extension | Raster tahlil uchun |
| 3D Analyst | Extension | DEM tahlil uchun |
| Image Analyst | Extension | NDSI kombinatsiya uchun |
| Python | 3.x (ArcPy) | Avtomatlashtirish uchun |

---

## 📥 MA'LUMOTLARNI YUKLASH

### ASTER DEM
1. https://earthdata.nasa.gov saytiga kiring
2. **ASTER GDEM v3** → hududni belgilang → `.tif` formatda yuklab oling
3. ArcGIS Pro → **Add Data** → DEM faylini qo'shing
4. **Projected Coordinate System**: WGS 1984 UTM Zone (mintaqaga mos)

### MODIS NDSI
1. https://search.earthdata.nasa.gov → `MOD10A1` mahsulotini qidiring
2. Tahlil qilinadigan yillar va oylarni tanlang
3. HDF formatda yuklab, ArcGIS Pro da `.tif` ga convert qiling:
   - **Tools → Multidimensional → Make Multidimensional Raster Layer**

---

---

## a) ❄️ QOR CHEGARASINI ANIQLASH

> **Maqsad:** Ma'lum balandlikdan yuqorida qor yil bo'yi saqlanadigan zonani aniqlash.

### Qadam 1 — DEM Yuklash va Tekshirish
```
Geoprocessing → Raster → Raster Properties
- NoData qiymatlarini tekshiring
- Koordinat tizimi: UTM yoki Geographic
```

### Qadam 2 — Balandlik Chegarasini Belgilash
```
Geoprocessing → Spatial Analyst Tools → Map Algebra → Raster Calculator

Formula:
Con("DEM.tif" >= 3500, 1, 0)

→ 3500 metrdan yuqori = 1 (qor zonasi)
→ Pastroq = 0 (qorsiz zona)
```

> 💡 **Izoh:** Chegara balandligini (3500 m) o'z mintaqangizga mos ravishda o'zgartiring. O'rta Osiyo uchun odatda 3200–4000 m oralig'i ishlatiladi.

### Qadam 3 — Qor Chegarasi Poligonini Yaratish
```
Geoprocessing → Conversion Tools → From Raster → Raster to Polygon

Input: Con natijasi raster
Output: Snow_Boundary.shp
Simplify: True
```

### Qadam 4 — Maydoni Hisoblash
```
Attribute Table → Add Field → "Area_km2" (Double)
Right-click → Calculate Geometry → Area (km²)
```

### Natija
| Parametr | Qiymat |
|----------|--------|
| Qor chegara balandligi | ≥ 3500 m (sozlanadi) |
| Chiquvchi fayl | `Snow_Boundary.shp` |
| Atribut | Area_km², Elev_Min, Elev_Max |

---

---

## b) 🧊 MUZLIK MASSASINI HISOBLASH

> **Maqsad:** DEM asosida muzlik hajmi (Volume) va maydonini (Area) modellashtirish.

### Qadam 1 — Muzlik Chegarasini Belgilash
```
Option A: Mavjud shapefile bo'lsa:
→ Geoprocessing → Spatial Analyst → Extraction → Extract by Mask
   Input DEM: ASTER_DEM.tif
   Mask: Glacier_Boundary.shp

Option B: Qo'lda digitizatsiya:
→ Insert → New Features → Polygon
→ Muzlik chegarasini chizing
→ Save
```

### Qadam 2 — Muzlik Qalinligini Baholash (Farinotti modeli)
```
Raster Calculator formulasi (soddalashtirilgan):

Thickness = ("DEM_max.tif" - "DEM_muzlik.tif") * 0.85

→ Yoki: f * Area^0.375 (empirik formula)
   f = 0.191 (oddiy muzliklar uchun)
```

### Qadam 3 — Hajmni Hisoblash
```
Geoprocessing → 3D Analyst Tools → Functional Surface → Surface Volume

Input Surface: Muzlik DEM raster
Reference Plane: Z = 0 (yoki asos yuzasi)
Output: Volume_Report.txt
```

### Qadam 4 — Jadval Yaratish
```
Attribute Table:
- MUZLIK_ID
- AREA_km2      → Calculate Geometry
- AVG_THICK_m   → Zonal Statistics as Table → MEAN
- VOLUME_km3    → Area × Thickness / 1e9
- YILI          → Qo'lda kiritish
```

### Natija
| Ko'rsatkich | Hisoblash usuli |
|-------------|----------------|
| Maydon (km²) | Calculate Geometry |
| O'rtacha qalinlik (m) | Zonal Statistics → MEAN |
| Hajm (km³) | Area × Qalinlik |

---

---

## c) 💧 ERITMA SUV OQIMINI HISOBLASH

> **Maqsad:** Balandlik gradient bo'yicha qor erishi va daryo havzalariga oqimini hisoblash.

### Qadam 1 — DEM Ni Tayyorlash
```
Geoprocessing → Spatial Analyst → Hydrology → Fill
Input DEM: ASTER_DEM.tif
Output: DEM_Filled.tif

→ Fill: DEM dagi chuqurchalarni to'ldiradi (oqim to'g'ri ishlashi uchun)
```

### Qadam 2 — Oqim Yo'nalishi (Flow Direction)
```
Geoprocessing → Spatial Analyst → Hydrology → Flow Direction
Input: DEM_Filled.tif
Output: FlowDir.tif
Flow direction type: D8
```

### Qadam 3 — Oqim Akkumulyatsiyasi (Flow Accumulation)
```
Geoprocessing → Spatial Analyst → Hydrology → Flow Accumulation
Input: FlowDir.tif
Output: FlowAcc.tif

→ Yuqori qiymatlar = Katta daryo tarmoqlari
```

### Qadam 4 — Daryo Tarmog'ini Ajratib Olish
```
Raster Calculator:
Con("FlowAcc.tif" > 1000, 1, NoData)
Output: Stream_Network.tif

Geoprocessing → Spatial Analyst → Hydrology → Stream to Feature
Output: Rivers.shp
```

### Qadam 5 — Havzalarni Belgilash
```
Geoprocessing → Spatial Analyst → Hydrology → Watershed
Input flow direction: FlowDir.tif
Pour point: Daryo chiqish nuqtasi (shapefile)
Output: Watershed.tif
```

### Qadam 6 — Eritma Suv Miqdori (SWE — Snow Water Equivalent)
```
Raster Calculator:
"Snow_Area.tif" * "Snow_Depth_m.tif" * 0.3

→ 0.3 = Qor zichligi (g/cm³, taxminiy qiymat)
→ Natija: Suv ekvivalenti (mm yoki m³)
```

### Natija
| Chiquvchi fayl | Tavsif |
|----------------|--------|
| `FlowDir.tif` | Oqim yo'nalishi |
| `FlowAcc.tif` | Oqim akkumulyatsiyasi |
| `Watershed.shp` | Havza chegaralari |
| `Rivers.shp` | Daryo tarmog'i |

---

---

## d) 🛰️ NDSI + DEM KOMBINATSIYASI

> **Maqsad:** MODIS NDSI bilan DEM ni birlashtirish — qaysi balandliklarda qor ko'proq saqlanishini tahlil qilish.

### Qadam 1 — NDSI Tasvirini Tayyorlash
```
MODIS MOD10A1 → NDSI kanal (Band 1)
Resample: 500m → 30m (DEM ga mos keltirish)

Geoprocessing → Data Management → Raster → Raster Processing → Resample
Input: MODIS_NDSI.tif
Output: NDSI_30m.tif
Resampling: Bilinear
```

### Qadam 2 — Qor Maskasini Yaratish
```
Raster Calculator:
Con("NDSI_30m.tif" >= 0.4, 1, 0)

→ NDSI ≥ 0.4 = Qor yuzasi
→ Qiymat 0.4 — standart Riggs et al. bo'yicha
Output: Snow_Mask.tif
```

### Qadam 3 — DEM Bilan Birlashtirish
```
Geoprocessing → Spatial Analyst → Zonal Statistics → Zonal Statistics as Table

Zone data: Balandlik zonalar (100m intervallar)
Input raster: Snow_Mask.tif
Statistics: MEAN, MAJORITY, AREA

→ Natijada: Har bir balandlik zonasida qor qoplama ulushi
```

### Qadam 4 — Balandlik Zonalar Yaratish
```
Raster Calculator (100m zonalar uchun):
Int("DEM.tif" / 100) * 100

Output: Elev_Zones.tif

Jadval:
Zone 3000 → 3100 m : Snow % = XX
Zone 3100 → 3200 m : Snow % = XX
...
```

### Qadam 5 — Vizualizatsiya
```
Symbology → Classify → Qor zichligi bo'yicha rang berish
Color Ramp: Blues (past) → White (yuqori qor)

Chart → Bar Chart:
X axis: Balandlik zonalar
Y axis: NDSI o'rtacha qiymati
```

### Natija
| Balandlik (m) | O'rtacha NDSI | Qor mavjudligi |
|---------------|---------------|----------------|
| < 3000 | < 0.2 | Yo'q |
| 3000–3500 | 0.3–0.5 | Mavsumiy |
| 3500–4000 | 0.5–0.7 | Ko'p oylik |
| > 4000 | > 0.7 | Doimiy |

---

---

## e) 🧭 ASPECT TAHLILI

> **Maqsad:** Janub va shimolga qaragan yonbag'irlarning qor saqlanishiga ta'sirini o'rganish.

### Qadam 1 — Aspect Raster Yaratish
```
Geoprocessing → Spatial Analyst Tools → Surface → Aspect

Input raster: ASTER_DEM.tif
Output: Aspect.tif

→ Qiymatlar: 0–360° (shimol = 0/360, janub = 180)
→ Flat yuzalar = -1
```

### Qadam 2 — Yo'nalish Zonalarini Klassifikatsiya
```
Raster Calculator — 8 ta yo'nalish:

North     = Con(("Aspect.tif" >= 337.5) | ("Aspect.tif" < 22.5), 1, 0)
Northeast = Con(("Aspect.tif" >= 22.5) & ("Aspect.tif" < 67.5), 2, 0)
East      = Con(("Aspect.tif" >= 67.5) & ("Aspect.tif" < 112.5), 3, 0)
Southeast = Con(("Aspect.tif" >= 112.5) & ("Aspect.tif" < 157.5), 4, 0)
South     = Con(("Aspect.tif" >= 157.5) & ("Aspect.tif" < 202.5), 5, 0)
Southwest = Con(("Aspect.tif" >= 202.5) & ("Aspect.tif" < 247.5), 6, 0)
West      = Con(("Aspect.tif" >= 247.5) & ("Aspect.tif" < 292.5), 7, 0)
Northwest = Con(("Aspect.tif" >= 292.5) & ("Aspect.tif" < 337.5), 8, 0)

→ Yoki: Reclass → Reclassify vositasi bilan
```

### Qadam 3 — Shimol va Janub Yonbag'irlarini Ajratish
```
Reclassify (soddalashtirilgan 2-sinf):

Shimol (N, NE, NW) = 1  → Qiymatlar: 0–67.5 va 292.5–360
Janub (S, SE, SW)  = 2  → Qiymatlar: 112.5–247.5
Sharq/G'arb       = 3  → Qolganlar

Output: NS_Aspect.tif
```

### Qadam 4 — Qor Bilan Taqqoslash
```
Zonal Statistics as Table:
Zone: NS_Aspect.tif
Input: Snow_Mask.tif (yoki NDSI)
Statistics: MEAN, SUM, AREA

→ Shimoliy yonbag'ir: O'rtacha NDSI yuqori = Ko'proq qor
→ Janubiy yonbag'ir: O'rtacha NDSI past = Kam qor
```

### Qadam 5 — Vizualizatsiya (Hillshade bilan)
```
Geoprocessing → Spatial Analyst → Surface → Hillshade
Input: ASTER_DEM.tif
Azimuth: 315 (shimoli-g'arb quyosh)
Altitude: 45°
Output: Hillshade.tif

→ Aspect + Hillshade + Snow_Mask layerlarini ustma-ust joylashtiring
→ Transparency: Hillshade 50%, Aspect 30%
```

### Natija — Kutilgan Tahlil
| Yo'nalish | Quyosh ta'siri | Qor saqlanishi |
|-----------|----------------|----------------|
| Shimol (N) | Kam (soya) | **Ko'p** ✅ |
| Shimoli-sharq (NE) | O'rtacha | O'rtacha |
| Janub (S) | Ko'p (to'g'ri) | **Kam** ❌ |
| Janubi-g'arb (SW) | Ko'p | Kam |

> 📌 **Ilmiy asos:** Shimoliy yarimshar uchun shimoliy yonbag'irlar (N, NW, NE) quyosh nurini kamroq qabul qiladi → temperatura pastroq → qor uzoqroq saqlanadi.

---

---

## f) 🌡️ IQLIM O'ZGARISHI MONITORING

> **Maqsad:** Yillar bo'yicha muzlik chegarasining ko'tarilishini kuzatish va tahlil qilish.

### Qadam 1 — Ko'p Yillik DEM Ma'lumotlarini Yig'ish
```
Manba: ASTER GDEM yoki TanDEM-X (2000, 2005, 2010, 2015, 2020, 2024)
→ Har bir yil uchun alohida DEM.tif fayllar
→ Bir xil proyeksiya va extent ga keltiring (Snap Raster ishlatib)
```

### Qadam 2 — Yillik Qor/Muzlik Maydonini Hisoblash
```
Har bir yil uchun:
1. NDSI Mask → Snow_YYYY.tif
2. Muzlik chegarasi → Glacier_YYYY.shp
3. Calculate Geometry → Area_km2

Jadval yarating:
| Yil  | Qor maydoni (km²) | Muzlik chegarasi (m) |
|------|------------------|---------------------|
| 2000 | 450.3            | 3200                |
| 2005 | 438.7            | 3250                |
| 2010 | 421.2            | 3310                |
| 2015 | 398.5            | 3380                |
| 2020 | 374.8            | 3450                |
| 2024 | 351.2            | 3520                |
```

### Qadam 3 — Muzlik Chegarasining Ko'tarilishini Hisoblash
```
Raster Calculator (DEMlar orasidagi farq):
"DEM_2024.tif" - "DEM_2000.tif"
Output: DEM_Change_2000_2024.tif

→ Musbat qiymatlar = Muzlik erishi (balandlik oshishi)
→ Manfiy qiymatlar = Qor to'planishi
```

### Qadam 4 — Change Detection (O'zgarishlarni Aniqlash)
```
Geoprocessing → Image Analyst → Change Detection Wizard

Method: Threshold
From: Glacier_2000.shp
To: Glacier_2024.shp
Output: Glacier_Change.shp

→ "Shrink" = Kichraygan zonalar (qizil)
→ "Expand" = Kengaygan zonalar (ko'k) [kamdan-kam]
```

### Qadam 5 — Trend Tahlili (Regression)
```
Python (ArcPy) yoki Charts:

import numpy as np
years = [2000, 2005, 2010, 2015, 2020, 2024]
elevation = [3200, 3250, 3310, 3380, 3450, 3520]

# Linear regression
slope, intercept = np.polyfit(years, elevation, 1)
print(f"Yillik ko'tarilish: {slope:.1f} m/yil")
# → ~13 m/yil ko'tarilish
```

### Qadam 6 — Vizualizatsiya (Time Series)
```
ArcGIS Pro → Charts → Line Chart
X axis: Yil
Y axis: Muzlik maydoni (km²) yoki Chegara balandligi (m)
Trend line: Linear yoki Polynomial
Export: PNG 300 dpi
```

### Natija — Ko'rsatkichlar
| Indikator | Hisoblash | Natija (misol) |
|-----------|-----------|----------------|
| Muzlik kamaishi (km²/yil) | ΔMaydon / ΔYil | −4.1 km²/yil |
| Chegara ko'tarilishi (m/yil) | ΔBalandlik / ΔYil | +13 m/yil |
| Umumiy yo'qotish (2000–2024) | Jami farq | −99 km² |
| Trend | Statistik | Keskin kamayish |

---

---

## 🗺️ UMUMIY VIZUALIZATSIYA TAVSIYALARI

### Xarita Dizayni
```
Layout:
├── Asosiy xarita panel (80%)
├── Kichik xarita (Overview) — yuqori o'ngda
├── Legend — pastki o'ngda
├── Scale bar — pastki chap
├── North arrow
└── Title + Ma'lumot manbai
```

### Rang Palitralari
| Tahlil | Tavsiya etilgan rang |
|--------|---------------------|
| Qor zonasi | Blues / White |
| Muzlik | Cyan → Blue |
| Eritma oqim | Light Blue → Dark Blue |
| Aspect | Hillshade (kulrang) + Overlay |
| O'zgarish (kamayish) | Qizil gradyent |
| O'zgarish (oshish) | Yashil gradyent |

### Export Sozlamalari
```
Share → Export Map:
- Format: TIFF yoki PNG
- DPI: 300 (nashr uchun), 96 (veb uchun)
- Extent: Current display yoki Layer extent
```

---

## 📊 BARCHA TAHLILLAR BO'YICHA YAKUNIY JADVAL

| # | Tahlil | Asosiy vosita | Kirish ma'lumot | Chiquvchi |
|---|--------|---------------|-----------------|-----------|
| a | Qor chegarasi | Raster Calculator (Con) | DEM | Snow_Boundary.shp |
| b | Muzlik massasi | Surface Volume, Zonal Stats | DEM + Muzlik chegara | Volume_Report.txt |
| c | Eritma suv oqimi | Hydrology toolset | DEM | Watershed.shp, Rivers.shp |
| d | NDSI + DEM | Zonal Stats, Resample | DEM + MODIS | NDSI_Elev_Table.csv |
| e | Aspect tahlili | Aspect, Reclassify | DEM | NS_Aspect.tif |
| f | Iqlim monitoring | Change Detection | Ko'p yillik DEM/NDSI | Change_Map.shp |

---

## 🔗 FOYDALI HAVOLALAR VA MANBALAR

| Manba | URL | Foydalanish |
|-------|-----|-------------|
| ASTER GDEM v3 | https://earthdata.nasa.gov | DEM yuklash |
| MODIS Snow (MOD10A1) | https://search.earthdata.nasa.gov | NDSI ma'lumotlari |
| ArcGIS Pro Hydrology | https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/an-overview-of-the-hydrology-tools.htm | Oqim tahlili |
| Glacier monitoring | https://www.glims.org | Muzlik inventari |
| RGI (Randolph Glacier Inventory) | https://www.glims.org/RGI/ | Global muzlik shapefile |
| SNAP (ESA) | https://step.esa.int | MODIS HDF ishlov berish |

---

## ⚠️ MUHIM ESLATMALAR

1. **Koordinat tizimi:** Barcha layerlar bir xil proyeksiyada bo'lsin (UTM tavsiya etiladi)
2. **Cell size moslashtirish:** DEM va NDSI rasterlarini bir xil o'lchamga keltiring (Resample)
3. **NoData qiymatlari:** Tahlildan oldin Fill va SetNull bilan tozalang
4. **Snapshot saqlash:** Har bir muhim qadam oldidan `.aprx` faylni saqlang
5. **Geodatabase ishlatish:** Shapefillar o'rniga File Geodatabase (.gdb) ko'proq samarali

---

*Fayl: ArcGIS_Pro_Qor_Muzlik_Monitoring.md*
*Versiya: 1.0 · Tuzilgan: 2026 yil*
*Tahlil turlari: a) Qor chegara · b) Muzlik massa · c) Eritma oqim · d) NDSI+DEM · e) Aspect · f) Iqlim monitoring*
