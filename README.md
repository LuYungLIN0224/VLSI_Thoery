# VLSI 課程專案

本專案為「超大型積體電路導論 (VLSI)」課程的實作內容，包含 **LAB1~LAB6** 及 **期末專題**。  
每個 LAB 皆包含教材 (PDF/PPT)、成果報告 (PDF)、與作業成果 (螢幕截圖)。  
透過這些練習，逐步建立從 **電路設計 → 模擬 → Layout → 驗證 → 元件設計 → 系統整合** 的完整觀念。

---

## 📂 資料夾結構

- **LAB1**：Cadence Virtuoso 基本邏輯閘設計
- **LAB2**：HSPICE 模擬流程
- **LAB3**：Laker Layout 設計
- **LAB4**：Calibre 驗證流程 (DRC/LVS/PEX)
- **LAB5**：PAD 匯入與核心電路整合
- **LAB6**：元件設計 (Resistor & Capacitor)
- **Final**：期末專題 (D Flip-Flop IC 設計)

---

## 🔬 LAB1 — 基本邏輯閘設計 (Cadence Virtuoso)

### 教材內容
- `0306 Virtuoso`：介紹 technology file、Schematic 工具與練習題。

### 學習重點
- 建立 Library 與 Cellview，熟悉 Virtuoso 操作。
- 繪製 MOSFET、VDD、GND、I/O Pin 的 Schematic。
- 執行 **DRC 驗證** 與模擬測試。

### 核心概念
- MOSFET 動作：PMOS → pull-up；NMOS → pull-down。
- 邏輯閘設計：Inverter、NAND、NOR、XOR、XNOR。
- **DRC**：確保電路符合製程規範。

### 成果展示
- PDF 報告：邏輯閘設計與模擬驗證。
- 螢幕截圖：Schematic、模擬波形、DRC 結果。

### 延伸應用
- 邏輯閘為 **Standard Cell Library** 基礎，可組成加法器、暫存器等複雜電路。

---

## 🔬 LAB2 — 數位電路模擬 (Virtuoso → HSPICE → CosmosScope)

### 教材內容
- `1001 Hspice`：介紹 HSPICE 指令 (.tran、.option post) 與 netlist 建立。

### 學習重點
- 熟悉 **Virtuoso → HSPICE → CosmosScope** 的模擬流程。
- 學會建立 netlist，加入電源與測試訊號。
- 執行瞬態模擬，觀察波形。

### 核心概念
- **pulse 訊號源**：作為測試輸入。
- **CMOS 邏輯閘原理**：NMOS/PMOS 導通與截止實現邏輯。
- **模擬流程**：Schematic → CDL export → HSPICE 模擬 → CosmosScope 波形觀察。

### 成果展示
- PDF 報告：各邏輯閘模擬波形。
- 螢幕截圖：HSPICE 模擬結果。

### 延伸應用
- HSPICE 驗證能減少流片錯誤，降低成本。
- 與 LAB1 的設計結合，形成完整設計驗證流程。

---

## 🔬 LAB3 — Layout 設計 (Laker)

### 教材內容
- `1015 laker`：Layout 工具操作、製程層說明 (Poly、Metal、Contact)。

### 學習重點
- 熟悉 Inverter、NAND、NOR、XOR 的 Layout 設計。
- 學習繪製多層結構 (Poly、N-WELL、Metal、Contact)。
- 執行 **DRC** 與 **LVS** 驗證。

### 核心概念
- **Poly/N-WELL/Contact/Metal 層** → 建立 MOSFET 與連線。
- **Guard Ring** → 降噪與提升穩定度。
- **DRC/LVS** → 確保設計合法且與 Schematic 一致。

### 成果展示
- PDF 報告：基本邏輯閘的 Layout 圖與驗證。
- 螢幕截圖：Laker Layout 畫面與檢查結果。

### 延伸應用
- Layout 設計是實體流片的必要步驟，確保設計可製造性。

---

## 🔬 LAB4 — 驗證流程 (Calibre)

### 教材內容
- `0408 Calibre`：介紹 DRC/LVS 檢查流程與錯誤修正。

### 學習重點
- 熟悉 **Calibre 驗證流程**。
- 學會執行 **DRC、LVS**。
- 認識 **PEX** 的角色。

### 核心概念
- **DRC**：檢查線寬、間距、接點是否符合法規。
- **LVS**：檢查 Layout 與 Schematic 是否一致。
- **PEX**：寄生效應萃取，提升後模擬準確性。

### 成果展示
- PDF 報告：Calibre 驗證流程與結果。
- 螢幕截圖：DRC、LVS 的執行畫面。

### 延伸應用
- 驗證確保設計能正確流片，提高成功率。
- DRC/LVS/PEX 是後端設計的核心。

---

## 🔬 LAB5 — PAD 設計與整合

### 教材內容
- `1119 PAD`：PAD 單元類型與 GDS 匯入教學。

### 學習重點
- 學會 PAD 匯入、擺放與繞線。
- 辨識並正確使用 Input、Output、Power、Ground、Corner PAD。
- 建立核心電路與 PAD 整合觀念。

### 核心概念
- **PAD 作為 IC 與外部環境的接口**。
- 提供訊號、電源、接地的連接。
- 為封裝與測試提供介面。

### 成果展示
- PDF 報告：PAD 設計與整合流程。
- 螢幕截圖：PAD 環繞核心電路的配置。

### 延伸應用
- PAD 設計為核心邏輯延伸至封裝與測試的重要步驟。

---

## 🔬 LAB6 — 元件設計 (Resistor & Capacitor)

### 教材內容
- `1203 CAP`、`1210 RES`：電阻與電容設計教材、SPICE netlist、MIMCAP 結構圖。

### 學習重點
- 熟悉電阻與電容在 CMOS 製程中的設計與 Layout。
- 使用 **SAB 層** 避免矽化。
- 學習 dummy 結構與匹配設計。

### 核心概念
- **電阻**：由 ρ、T、L、W、Rs 決定；Poly 電阻常用於類比電路。  
- **電容**：由兩層導體與介質形成；Double Poly Capacitor 提升穩定性。  
- **匹配設計**：dummy、common-centroid 提升精度。

### 成果展示
- PDF 報告：電阻/電容設計方法與應用。  
- 螢幕截圖：版圖設計圖與結構圖。

### 延伸應用
- 基礎元件設計應用於放大器、PLL、ADC/DAC、RF 電路。

---

## 🏆 Final — 期末專題 (D Flip-Flop IC 設計)

### 專案內容
- 設計一顆具 **D Flip-Flop 功能的小型 IC**。  
- 工具：Cadence、HSPICE、Calibre。

### 學習重點
- 完整 IC 設計流程：Schematic → 模擬 → Layout → 驗證 → PEX → Post-simulation。
- 學會繞線演算法：Left-Edge、Dog-Leg。
- 認識寄生效應的影響與解決方式。

### 核心概念
- **寄生電阻**：金屬線、Via、Contact；影響延遲與功耗。  
- **寄生電容**：金屬耦合、P-N 接面；影響訊號完整性。  
- **Leakage Current**：高頻高溫下漏電問題。  

### 成果展示
- PDF 報告：D Flip-Flop 設計流程與驗證。  
- 圖片：Layout、DRC/LVS/PEX 結果。

### 延伸應用
- D Flip-Flop 是暫存器、計數器與時序電路的基礎。  
- 此專題整合所有 LAB 的知識，模擬完整 IC 設計到流片的流程。

---
