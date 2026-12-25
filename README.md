🌐 **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [繁體中文](README.zh-TW.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Nederlands](README.nl.md) · [Português (BR)](README.pt-BR.md)

# Land Area Units (51 Global & Regional) & WGS84 Geodesy Reference

An open, canonical reference dataset (`land-area-units-51.csv`) of **51 land area units** (7 global + 44 regional) anchored to exact square meters (`m²`), plus engineering notes on **WGS84 ellipsoidal area calculation (Karney 2013)** and common regional unit conversion traps.

Maintained by [Alex Abrashkin / OkiApps](https://okiapps.com/) alongside the iPhone app **[Land Area & Distance: GPS Map](https://land-area.okiapps.com/)** ([App Store](https://apps.apple.com/app/id6845757316?pt=128875023&ct=github-landarea-en&mt=8)).

## Free Browser Tools (Zero Tracking, 100% Client-Side)

- **45 Regional & Global Land Area Converters (Interactive Pairs):** https://land-area.okiapps.com/convert/
- **Free 51-Unit Land Area Converter:** https://land-area.okiapps.com/land-area-converter/
- **Free Fence Length, Posts & Plot Area Calculator:** https://land-area.okiapps.com/fence-calculator/
- **WGS84 Land Area Accuracy & Regional Units Guide:** https://land-area.okiapps.com/guides/wgs84-land-area-accuracy/
- **How Land Area Works & Detailed FAQ:** https://land-area.okiapps.com/how-it-works/
- **Honest Comparison (Land Area vs GPS Fields Area Measure vs Planimeter vs Google Earth):** https://land-area.okiapps.com/compare/

Available in 8 full web languages:
[English](https://land-area.okiapps.com/) · [Русский](https://land-area.okiapps.com/ru/) · [ไทย](https://land-area.okiapps.com/th/) · [简体中文](https://land-area.okiapps.com/zh-hans/) · [العربية](https://land-area.okiapps.com/ar-sa/) · [Português (Brasil)](https://land-area.okiapps.com/pt-br/) · [Tiếng Việt](https://land-area.okiapps.com/vi/) · [Español (México)](https://land-area.okiapps.com/es-mx/)

---

## Why WGS84 Geodesy Matters

Flat Web Mercator (`EPSG:3857`) area calculations scale linearly by `1 / cos(latitude)` and quadratically in area by **`1 / cos²(latitude)`**:
- At `30°` latitude: **+33%** area inflation if uncorrected.
- At `45°` latitude: **+100%** (2×) area inflation if uncorrected.

Computing polygon area directly on the **WGS84 reference ellipsoid** via **Karney (2013), *Algorithms for geodesics* (*Journal of Geodesy*, 87:43–55)** keeps numerical error below **0.01%** from small yards (`10 m²`) to large agricultural estates (`10,000+ ha`), including polygons with inner cutouts and crossings of the 180th meridian.

---

## High-Risk Regional Unit Traps (2× to 14.5× Errors)

| Unit Family | Regional Variants | Exact `m²` | Error If Confused |
| --- | --- | --- | --- |
| **Alqueire (Brazil)** | Paulista vs Mineiro/GO vs Norte vs Baiano | `24,200` / `48,400` / `27,225` / `96,800` | Up to **4×** error |
| **Bigha (India)** | West Bengal & Assam vs Gujarat vs Bihar vs UP/RJ Pucca | `1,337.80` / `1,618.74` / `2,528.82` / `2,529.29` | Nearly **2×** error |
| **Sào / Mẫu (Vietnam)** | North (`Bắc`) vs Central (`Trung`) vs South (`Nam`) | `360` / `500` / `1,000` (`Sào`) | **2.78×** North vs South |
| **Fen 分 (East Asia)** | Mainland China vs Taiwan (`分 台灣`) | `66.67` vs `969.92` | **14.5×** difference |
| **Dunam (Middle East)** | Metric Dunam vs Iraqi Dunam | `1,000` vs `2,500` | **2.5×** discrepancy |

---

## Complete 51 Land Area Units Table (`land-area-units-51.csv`)

| ID | Symbol | Name | Region | Exact `m²` per 1 unit |
| --- | --- | --- | --- | --- |
| `sq_m` | m² | Square Meter | Global (SI) | `1.000000` |
| `hectare` | ha | Hectare | Global (Metric) | `10000.000000` |
| `sq_km` | km² | Square Kilometer | Global (Metric) | `1000000.000000` |
| `acre` | ac | International Acre | US / UK / Global | `4046.856422` |
| `sq_ft` | ft² | Square Foot | US / UK / Imperial | `0.092903` |
| `sq_yd` | yd² | Square Yard | US / UK / Imperial | `0.836127` |
| `sq_mi` | mi² | Square Mile | US / UK / Imperial | `2589988.110336` |
| `are` | a | Are | Europe / Metric | `100.000000` |
| `sotka` | сот. | Sotka (Сотка) | CIS / Eastern Europe | `100.000000` |
| `donum` | dönüm | Dönüm / Dekar | Turkey / Balkans | `1000.000000` |
| `stremma` | στρέμμα | Stremma (Metric) | Greece | `1000.000000` |
| `maal` | mål | Mål (Decare) | Norway | `1000.000000` |
| `thai_rnw` | R-N-W | Rai–Ngan–Tarang Wah (compound) | Thailand | `1600.000000` |
| `rai` | ไร่ | Rai (ไร่) | Thailand | `1600.000000` |
| `ngan` | งาน | Ngan (งาน) | Thailand | `400.000000` |
| `tarang_wah` | ตร.วา | Tarang Wah (ตร.วา) | Thailand | `4.000000` |
| `sao_north` | sào (Bắc) | Sào — North (Bắc Bộ) | Vietnam (North) | `360.000000` |
| `mau_north` | mẫu (Bắc) | Mẫu — North (Bắc Bộ) | Vietnam (North) | `3600.000000` |
| `sao_central` | sào (Trung) | Sào — Central (Trung Bộ) | Vietnam (Central) | `500.000000` |
| `mau_central` | mẫu (Trung) | Mẫu — Central (Trung Bộ) | Vietnam (Central) | `5000.000000` |
| `sao_south` | sào (Nam) | Sào — South (Nam Bộ) | Vietnam (South) | `1000.000000` |
| `mau_south` | mẫu (Nam) | Mẫu — South (Nam Bộ) | Vietnam (South) | `10000.000000` |
| `tumbak` | tumbak | Tumbak (Bata) | Indonesia (West Java) | `14.000000` |
| `rante` | rante | Rante | Indonesia (Sumatra) | `400.000000` |
| `cent` | cent | Cent (1/100 acre) | India (South) | `40.468564` |
| `guntha` | guntha | Guntha (1/40 acre) | India (MH/KA/GJ) | `101.171411` |
| `bigha_up_rj_pucca` | bigha (UP/RJ Pucca) | Bigha — UP / Rajasthan Pucca (27,225 ft²) | India (UP / RJ) | `2529.285264` |
| `bigha_wb` | bigha (WB) | Bigha — West Bengal (14,400 ft²) | India (West Bengal) | `1337.803776` |
| `bigha_gj` | bigha (GJ) | Bigha — Gujarat (17,424 ft²) | India (Gujarat) | `1618.742569` |
| `bigha_as` | bigha (AS) | Bigha — Assam (14,400 ft²) | India (Assam) | `1337.803776` |
| `bigha_br` | bigha (BR) | Bigha — Bihar (27,220 ft²) | India (Bihar) | `2528.820749` |
| `marla_in` | marla (IN) | Marla — India (272.25 ft²) | India (Punjab/HR/JK) | `25.292853` |
| `kanal_in` | kanal (IN) | Kanal — India (5,445 ft²) | India (North) | `505.857053` |
| `tsubo` | 坪 | Tsubo / Ping (坪) | Japan / Taiwan | `3.305785` |
| `jp_tan` | 反 | Tan (反 = 300 坪) | Japan | `991.735537` |
| `jp_cho` | 町 | Chō (町 = 3,000 坪) | Japan | `9917.355372` |
| `kr_pyeong` | 평 | Pyeong (평, traditional ref) | South Korea | `3.305785` |
| `cn_mu` | 亩 | Mu (亩, Mainland China) | China (Mainland) | `666.666667` |
| `tw_fen` | 分 (台灣) | Taiwan Fen (分 台灣 = 293.4 坪) | Taiwan | `969.917355` |
| `alqueire_paulista` | alq. Paulista | Alqueire Paulista (SP) | Brazil (São Paulo) | `24200.000000` |
| `alqueire_mineiro` | alq. Mineiro/GO | Alqueire Mineiro / Goiano | Brazil (MG / GO / RJ) | `48400.000000` |
| `alqueire_norte` | alq. Norte | Alqueire do Norte | Brazil (North) | `27225.000000` |
| `alqueire_baiano` | alq. Baiano | Alqueire Baiano | Brazil (Bahia) | `96800.000000` |
| `tarefa_ba` | tar. (BA) | Tarefa Baiana | Brazil (Bahia) | `4356.000000` |
| `tarefa_ce_se` | tar. (CE/SE) | Tarefa (Ceará / Sergipe) | Brazil (CE / SE) | `3052.000000` |
| `manzana` | mz | Manzana (Central America) | Central America | `7000.000000` |
| `tarea` | tarea | Tarea (Dominican Republic) | Dominican Republic | `628.860000` |
| `dunam` | dunam | Metric Dunam (دونم) | Middle East / Israel / Jordan | `1000.000000` |
| `iraqi_dunam` | dunam (IQ) | Iraqi Dunam (دونم عراقي) | Iraq | `2500.000000` |
| `feddan` | feddan | Feddan (فدان) | Egypt / Sudan / Syria | `4200.830000` |
| `feddan_fqs` | F-Q-S | Feddan–Qirat–Sahm (compound) | Egypt | `4200.830000` |

---

## На русском языке

Открытый справочник **51 единицы площади земли** (`7` глобальных + `44` региональных, включая сотку, ар, гектар, акр, тайскую триаду `Рай–Нган–Таранг Ва`, 4 вида бразильского `Alqueire`, 5 видов индийской `Bigha`, вьетнамские `Sào/Mẫu`, египетский `Феддан–Кират–Сахм`, японский `Цубо`, китайский `Му` и тайваньский `Фэнь`) с точными коэффициентами к `1 м²` и разбором геодезии **WGS84 (алгоритм Карни)**.

- **45 интерактивных пар конвертеров единиц площади (EN):** https://land-area.okiapps.com/convert/
- **Бесплатный онлайн-конвертер 51 единицы площади:** https://land-area.okiapps.com/ru/land-area-converter/
- **Бесплатный калькулятор длины забора, столбов и площади участка:** https://land-area.okiapps.com/ru/fence-calculator/
- **Руководство по точности WGS84 и региональным единицам:** https://land-area.okiapps.com/ru/guides/wgs84-land-area-accuracy/
- **Приложение для iPhone (App Store):** https://apps.apple.com/app/id6845757316?pt=128875023&ct=github-landarea-ru&mt=8

---

## Disclaimer & License

- **Disclaimer:** Smartphone GPS and satellite map measurements are approximate planning tools and do not replace a licensed land surveyor for legal deeds, property boundaries, or cadastral filings.
- **License:** Dataset (`land-area-units-51.csv`) and documentation are released under the **MIT License**.
