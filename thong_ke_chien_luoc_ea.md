# 📊 Thống Kê Chiến Lược Theo Từng EA

> [!NOTE]
> Phân tích chi tiết source code của **22 EA** trong bộ sưu tập MT4/MT5 Trading EA Collections (Nkanven).
> Bao gồm cả EA giao dịch tự động, công cụ hỗ trợ, và EA cảnh báo tín hiệu.

---

## 📋 Tổng Quan Nhanh

| #   | EA                       | Nền tảng | Loại chiến lược            | Chỉ báo chính           | Tự động giao dịch  |
| --- | ------------------------ | -------- | -------------------------- | ----------------------- | ------------------ |
| 1   | AreaBreaker              | MQL5     | Breakout S/R               | ZigZag, ATR             | ✅                 |
| 2   | AsianBreak               | MQL5     | Breakout phiên Á           | Price Action            | ✅                 |
| 3   | CandleCount              | MQL5     | Momentum / Trend           | SMA                     | ✅                 |
| 4   | Dam Launch               | MQL5     | Breakout vùng tích lũy     | ATR                     | ✅                 |
| 5   | Equilibrium              | MQL5     | Trend / Mean Reversion     | Ichimoku, ATR           | ✅                 |
| 6   | GDeaLite                 | MQL5     | MA Crossover               | Fast SMA, Slow SMA, ATR | ✅                 |
| 7   | GeminiHedge              | MQL5     | Grid / DCA Hedging         | Price Action            | ✅                 |
| 8   | Gervis                   | MQL5     | DCA / Mean Reversion       | Fast SMA, Slow SMA, ATR | ✅                 |
| 9   | HighTension              | MQL5     | Trend Following            | MA-Slope (custom)       | ✅                 |
| 10  | MAGrid                   | MQL5     | Grid + MA Breakout         | SMA 200, ATR            | ✅                 |
| 11  | MidNightAngel            | MQL5     | Breakout nửa đêm           | Price Action            | ✅                 |
| 12  | NYMidnightBreak          | MQL5     | Breakout nửa đêm NY        | Price Action            | ✅                 |
| 13  | TheChallenger            | MQL5     | Multi-Strategy (Prop Firm) | ATR                     | ✅                 |
| 14  | TrendlinesEA             | MQL5     | Breakout Trendline         | Trendline thủ công      | ⚡ Bán tự động     |
| 15  | MuzzlingAlligatorWatcher | MQL4/5   | Trend / Breakout           | Alligator, SMA 200      | ❌ Cảnh báo        |
| 16  | LotCalTrader             | MQL4     | Công cụ hỗ trợ             | —                       | ❌ Tiện ích        |
| 17  | Lotcal                   | MQL5     | Công cụ hỗ trợ             | —                       | ❌ Tiện ích        |
| 18  | StarRiskCalculatorTrader | MQL5     | Công cụ hỗ trợ             | —                       | ❌ Tiện ích        |
| 19  | Telegram2MT4             | MQL4     | Trade Copier               | —                       | ✅ (theo tín hiệu) |
| 20  | NewCandleAlert           | MQL4/5   | Cảnh báo nến mới           | —                       | ❌ Tiện ích        |
| 21  | EA_Template_1.0          | MQL5     | Template OOP               | —                       | ❌ Mẫu             |
| 22  | Sessions                 | MQL5     | Multi-Session Breakout     | Price Action            | ✅                 |

---

## 🏷️ Phân Loại Theo Nhóm Chiến Lược

```mermaid
mindmap
  root((EA Collections))
    Breakout
      AreaBreaker
      AsianBreak
      Dam Launch
      MidNightAngel
      NYMidnightBreak
      Sessions
    Trend Following
      GDeaLite
      Gervis
      HighTension
      Equilibrium
    Grid / DCA
      MAGrid
      GeminiHedge
    Multi-Strategy
      TheChallenger
      CandleCount
    Bán tự động
      TrendlinesEA
      MuzzlingAlligatorWatcher
    Công cụ hỗ trợ
      LotCalTrader
      Lotcal
      StarRiskCalculatorTrader
      Telegram2MT4
      NewCandleAlert
      EA_Template_1.0
```

---

## 🔍 Phân Tích Chi Tiết Từng EA

---

### 1. AreaBreaker (MQL5)

> [!IMPORTANT]
> Chiến lược Breakout dựa trên vùng Hỗ trợ / Kháng cự được xác định bởi ZigZag.

**📁 File:** [`AreaBreaker.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/AreaBreaker.mq5)

| Thuộc tính           | Chi tiết                                   |
| -------------------- | ------------------------------------------ |
| **Loại chiến lược**  | Breakout vùng S/R                          |
| **Chỉ báo sử dụng**  | ZigZag (qua `iCustom`), ATR                |
| **Bộ lọc thời gian** | Có — `TradingHourStart` / `TradingHourEnd` |

**Logic vào lệnh:**

- Sử dụng chỉ báo ZigZag (với `LookBack` và `Sensitivity` cấu hình được) để quét các đỉnh/đáy lịch sử
- Nhóm các đỉnh/đáy thành các vùng Hỗ trợ (Support) và Kháng cự (Resistance) — gọi là `SRLevels`
- Vẽ đường ngang tại các vùng này trên biểu đồ
- **Mua:** Giá phá vỡ lên trên vùng kháng cự
- **Bán:** Giá phá vỡ xuống dưới vùng hỗ trợ

**Logic thoát lệnh:**

- Stop Loss: Cố định hoặc dựa trên ATR
- Take Profit: Cố định hoặc dựa trên ATR
- Trailing Stop, Breakeven trigger
- "Profit Runner" — trailing lợi nhuận đang mở

**Quản lý rủi ro:**

- Lot size tự động tính theo % Equity / Balance / Free Margin
- Giới hạn: Max Spread, Min/Max Lot, Slippage
- Hệ thống Martingale phục hồi (tùy chọn bật/tắt qua `ActiveMartingale`)

**Thư viện liên quan:**
[`A_EntriesManagement.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/A_EntriesManagement.mqh) · [`A_HistoryChecker.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/A_HistoryChecker.mqh) · [`A_LotSizeCal.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/A_LotSizeCal.mqh) · [`A_Parameters.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/A_Parameters.mqh) · [`A_TradingHour.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/A_TradingHour.mqh)

---

### 2. AsianBreak (MQL5)

> [!IMPORTANT]
> Chiến lược Breakout phiên giao dịch châu Á — giao dịch khi London/NY phá vỡ biên độ phiên Á.

**📁 File:** [`AsianBreak.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/AsianBreak.mq5)

| Thuộc tính           | Chi tiết                                     |
| -------------------- | -------------------------------------------- |
| **Loại chiến lược**  | Breakout theo phiên (Asian Session Breakout) |
| **Chỉ báo sử dụng**  | Không — pure Price Action                    |
| **Bộ lọc thời gian** | Có — giờ phiên Á là cốt lõi                  |

**Logic vào lệnh:**

- Tính toán mức Cao/Thấp (High/Low) của phiên giao dịch châu Á (mặc định 0:00–7:00 giờ server)
- Sau khi phiên Á đóng, đặt 2 lệnh chờ:
  - **Buy Stop** phía trên High phiên Á + buffer pips
  - **Sell Stop** phía dưới Low phiên Á - buffer pips
- Khi một lệnh kích hoạt → lệnh còn lại bị xóa (logic OCO — One-Cancels-Other)

**Logic thoát lệnh:**

- Stop Loss: Đặt tại cạnh đối diện của biên độ phiên Á
- Take Profit: Cố định hoặc theo tỷ lệ R:R
- Hết hạn: Xóa lệnh chờ nếu không kích hoạt sau thời gian cấu hình
- Tùy chọn đóng tất cả cuối ngày

**Quản lý rủi ro:**

- Lot size theo % rủi ro / khoảng cách SL (= biên độ phiên Á)
- Max spread filter
- Chỉ 1 lệnh/ngày

---

### 3. CandleCount (MQL5)

> [!TIP]
> EA dựa trên momentum nến liên tiếp, có tích hợp DCA Hedging trên 2 sản phẩm.

**📁 File:** [`CandleCount.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/CandleCount.mq5)

| Thuộc tính           | Chi tiết                               |
| -------------------- | -------------------------------------- |
| **Loại chiến lược**  | Momentum / Trend Continuation          |
| **Chỉ báo sử dụng**  | Simple Moving Average (SMA)            |
| **Bộ lọc thời gian** | Có — Day / Night / Day+Night / All Day |

**Logic vào lệnh:**

- Đếm số nến cùng hướng liên tiếp (`InpSameCandleCount`, mặc định = 2)
- Vào lệnh khi chuỗi nến cùng hướng đóng trên/dưới SMA để xác nhận xu hướng
- **Mua:** N nến tăng liên tiếp + đóng trên SMA
- **Bán:** N nến giảm liên tiếp + đóng dưới SMA

**Logic thoát lệnh:**

- TP/SL cố định theo điểm (points)
- Tính năng đóng khẩn cấp cho các chu kỳ thua lỗ

**Quản lý rủi ro:**

- Lot size Auto hoặc Fixed
- Max risk per trade cấu hình được

**Tính năng đặc biệt:**

- **DCA Hedging trên 2 sản phẩm** — giao dịch đồng thời 2 cặp tương quan/nghịch tương quan
- Bộ lọc thời gian đa phiên (Day / Night / cả hai / 24h)

**Thư viện liên quan:** [`CandleCount/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/CandleCount)

---

### 4. Dam Launch (MQL5)

> [!IMPORTANT]
> Chiến lược Breakout vùng tích lũy — phát hiện vùng giá nén chặt ("dam") rồi giao dịch khi giá phá vỡ.

**📁 File:** [`Dam Launch.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/Dam%20Launch.mq5)

| Thuộc tính           | Chi tiết                                            |
| -------------------- | --------------------------------------------------- |
| **Loại chiến lược**  | Breakout vùng tích lũy (Accumulation Zone Breakout) |
| **Chỉ báo sử dụng**  | ATR (đo biến động)                                  |
| **Bộ lọc thời gian** | Có — giờ giao dịch + bộ lọc ngày trong tuần         |

**Logic vào lệnh:**

- Phát hiện vùng "đập" (dam) — khu vực giá nén chặt với biến động thấp
- Vùng dam = chuỗi nến liên tiếp có thân nhỏ nằm trong biên độ hẹp
- **Mua:** Giá phá vỡ lên trên vùng dam bằng nến tăng mạnh (thân > mức tối thiểu)
- **Bán:** Giá phá vỡ xuống dưới vùng dam bằng nến giảm mạnh

**Logic thoát lệnh:**

- SL: Cạnh đối diện vùng dam
- TP: Theo tỷ lệ R:R
- Trailing Stop
- Đóng khi tín hiệu ngược

**Quản lý rủi ro:**

- Lot size theo % rủi ro
- Giới hạn số vị thế tối đa
- Bộ lọc spread
- Kiểm tra lịch sử tránh giao dịch lặp cùng vùng

**Thư viện liên quan:**
[`DL_EntriesManagement.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/DL_EntriesManagement.mqh) · [`DL_LotSizeCal.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/DL_LotSizeCal.mqh) · [`DL_TradingBoundaries.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/DL_TradingBoundaries.mqh) · [`DL_CheckHistory.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/DL_CheckHistory.mqh)

---

### 5. Equilibrium (MQL5)

> [!IMPORTANT]
> Chiến lược dựa trên Ichimoku Kinko Hyo — giao dịch khi giá mất cân bằng so với "đám mây" Kumo.

**📁 File:** [`Equilibrium.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/Equilibrium.mq5)

| Thuộc tính           | Chi tiết                                                     |
| -------------------- | ------------------------------------------------------------ |
| **Loại chiến lược**  | Trend Following / Mean Reversion                             |
| **Chỉ báo sử dụng**  | Ichimoku Kinko Hyo (Tenkan, Kijun, Senkou A/B, Chinkou), ATR |
| **Bộ lọc thời gian** | Có — giờ hoạt động qua `DL_CheckOperationHours.mqh`          |

**Logic vào lệnh:**

- Dùng các thành phần Ichimoku để xác định trạng thái cân bằng của xu hướng
- **Mua:** Giá phá vỡ lên trên đám mây Kumo HOẶC Tenkan-sen cắt lên trên Kijun-sen
- **Bán:** Giá phá vỡ xuống dưới Kumo HOẶC Tenkan cắt xuống dưới Kijun

**Logic thoát lệnh:**

- SL/TP động dựa trên ATR — tự điều chỉnh theo biến động thị trường
- Profit Runner động cho trailing lợi nhuận

**Quản lý rủi ro:**

- Lot size theo % Balance / Equity (dùng chung `DL_LotSizeCal.mqh`)
- Bộ lọc giờ giao dịch

**Thư viện liên quan:**
[`E_EntriesManagement.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/E_EntriesManagement.mqh) · [`E_Parameters.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/E_Parameters.mqh) · [`E_CheckHistory.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/E_CheckHistory.mqh) · [`E_ClosePositions.mqh`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/E_ClosePositions.mqh)

---

### 6. GDeaLite (MQL5)

> [!TIP]
> EA gọn nhẹ theo chiến lược giao cắt MA kinh điển, tích hợp ATR cho quản lý rủi ro.

**📁 File:** [`GDeaLite.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/GDeaLite.mq5)

| Thuộc tính           | Chi tiết                   |
| -------------------- | -------------------------- |
| **Loại chiến lược**  | Moving Average Crossover   |
| **Chỉ báo sử dụng**  | Fast SMA, Slow SMA, ATR    |
| **Bộ lọc thời gian** | Có — Start Hour / End Hour |

**Logic vào lệnh:**

- Giao cắt trung bình động kinh điển:
- **Mua:** Fast SMA cắt lên trên Slow SMA
- **Bán:** Fast SMA cắt xuống dưới Slow SMA

**Logic thoát lệnh:**

- SL: Hệ số ATR (`InpAtrStopLossFactor`) hoặc SL cố định
- TP: Theo mode cấu hình (cố định / ATR)

**Quản lý rủi ro:**

- Lot size Auto/Fixed
- Max Spread, Slippage giới hạn chặt chẽ

**Thư viện liên quan:** [`GDea/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/GDea)

---

### 7. GeminiHedge (MQL5)

> [!WARNING]
> Chiến lược Grid + DCA Hedging trên 2 sản phẩm — rủi ro cao, cần quản lý vốn kỹ.

**📁 File:** [`GeminiHedge.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/GeminiHedge.mq5)

| Thuộc tính           | Chi tiết                                |
| -------------------- | --------------------------------------- |
| **Loại chiến lược**  | Grid / DCA Hedging song song 2 sản phẩm |
| **Chỉ báo sử dụng**  | Price Action / Đếm nến liên tiếp        |
| **Bộ lọc thời gian** | Có — bộ lọc phiên ngày/đêm riêng biệt   |

**Logic vào lệnh:**

- Giao dịch đồng thời 2 sản phẩm tương quan/nghịch tương quan (VD: EURUSD và USDCHF)
- Đặt lệnh chờ Limit/Stop dựa trên đếm nến liên tiếp và khoảng callback (`InpBuyCallBack`)
- Mở cả lệnh Mua và Bán để hedge lẫn nhau

**Logic thoát lệnh:**

- **Basket Profit:** Đóng toàn bộ giỏ lệnh khi lợi nhuận ròng đạt ngưỡng `InpWholePositionTP` (%)
- Không dùng TP riêng lẻ cho từng lệnh

**Quản lý rủi ro:**

- Giới hạn số lần callback tối đa (`InpMaxCallBack`)
- Theo dõi lãi/lỗ ròng toàn bộ giỏ lệnh

**Tính năng đặc biệt:**

- Module `DCAManager.mqh` xử lý grid đa chân trên 2 sản phẩm
- Trung hòa rủi ro hướng (directional risk neutralization)

**Thư viện liên quan:** [`GeminiHedge/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/GeminiHedge)

---

### 8. Gervis (MQL5)

> [!TIP]
> Chiến lược DCA + Mean Reversion kết hợp trung bình động, tự động DCA khi giá đi ngược.

**📁 File:** [`Gervis.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/Gervis.mq5)

| Thuộc tính           | Chi tiết                            |
| -------------------- | ----------------------------------- |
| **Loại chiến lược**  | DCA / Mean Reversion / Trend        |
| **Chỉ báo sử dụng**  | Fast SMA (10), Slow SSMA (200), ATR |
| **Bộ lọc thời gian** | Có — giờ giao dịch server           |

**Logic vào lệnh:**

- Sử dụng momentum giá (`gPriceChange`, `gLastHighestPrice`) và giao cắt MA
- Khi giao dịch đi ngược → tự động DCA (Dollar Cost Averaging) qua `EntriesManagerDCA.mqh`

**Logic thoát lệnh:**

- SL: Cố định / Auto / ATR × Multiplier (mặc định 3)
- TP: Cố định / Auto
- Kiểm tra tổng vị thế và lệnh chờ để thoát động

**Quản lý rủi ro:**

- Auto lot (mặc định 0.5% rủi ro/lệnh)
- Max Spread: 20 points, Slippage limit
- Giới hạn vị thế tối đa qua logic DCA

**Thư viện liên quan:** [`Gervis/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/Gervis)

---

### 9. HighTension (MQL5)

> [!IMPORTANT]
> Chiến lược Trend Following dựa trên độ dốc (slope) của MA — chỉ báo tùy chỉnh MA-Slope.

**📁 File:** [`HighTension.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/HighTension.mq5)

| Thuộc tính           | Chi tiết                                                                      |
| -------------------- | ----------------------------------------------------------------------------- |
| **Loại chiến lược**  | Trend Following                                                               |
| **Chỉ báo sử dụng**  | Custom Indicator `Nkanven\MA-Slope` (giá trị MA + buffer màu cho hướng slope) |
| **Bộ lọc thời gian** | Không                                                                         |

**Logic vào lệnh:**

- Đọc `currentColor` và `currentMA` từ chỉ báo MA-Slope trên mỗi nến mới
- Vào lệnh theo hướng màu slope:
  - **Mua:** Slope đổi sang màu tăng (bullish)
  - **Bán:** Slope đổi sang màu giảm (bearish)

**Logic thoát lệnh:**

- SL: Cố định (mặc định 200 points) hoặc Auto dựa trên N nến gần nhất (mặc định 10 nến)
- TP: Cố định (mặc định 60 points) hoặc Multiplier
- `CloseTransactions()` — đóng khẩn cấp khi điều kiện không còn hợp lệ

**Quản lý rủi ro:**

- Auto lot (mặc định 0.5%)
- Min/Max lot size, Max Spread (15), Slippage (1)
- Tùy chọn tắt SL hoàn toàn

**Thư viện liên quan:** [`HighTension/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/HighTension)

---

### 10. MAGrid (MQL5)

> [!WARNING]
> Chiến lược Grid + Trend theo MA 200 — tự động đặt lưới lệnh chờ với khoảng cách ATR.

**📁 File:** [`MAGrid.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/MAGrid.mq5)

| Thuộc tính           | Chi tiết                         |
| -------------------- | -------------------------------- |
| **Loại chiến lược**  | Moving Average Grid / Breakout   |
| **Chỉ báo sử dụng**  | SMA 200, ATR (14)                |
| **Bộ lọc thời gian** | Có — `InStartHour` / `InEndHour` |

**Logic vào lệnh:**

- **Giá trên SMA 200:** Mua + đặt lệnh chờ Buy Stop/Limit theo lưới ATR
- **Giá dưới SMA 200:** Bán + đặt lệnh chờ Sell Stop/Limit theo lưới ATR
- Khoảng cách lưới = ATR × hệ số cấu hình

**Logic thoát lệnh:**

- Đóng tất cả Buy + xóa lệnh chờ nếu giá đóng dưới SMA
- Đóng tất cả Sell + xóa lệnh chờ nếu giá đóng trên SMA
- TP/SL: Cố định / Auto / ATR-based

**Quản lý rủi ro:**

- Auto lot (mặc định 0.5%)
- Max Spread (20), Slippage (5)
- SL có thể dựa trên ATR

**Thư viện liên quan:** [`MAGrid/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/MAGrid)

---

### 11. MidNightAngel (MQL5)

> [!IMPORTANT]
> EA Breakout nửa đêm — thiết kế đặc biệt cho Prop Firm Challenge (FTMO, The5ers...).

**📁 File:** [`MidNightAngel.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/MidNightAngel.mq5)

| Thuộc tính           | Chi tiết                                                    |
| -------------------- | ----------------------------------------------------------- |
| **Loại chiến lược**  | Breakout theo giá mở cửa nửa đêm                            |
| **Chỉ báo sử dụng**  | Không — pure Price Action / Time-based                      |
| **Bộ lọc thời gian** | Có — giờ bắt đầu giao dịch cấu hình (`InpTradingHourStart`) |

**Logic vào lệnh:**

- Xác định giá mở cửa tại thời điểm nửa đêm (midnight server time)
- Giao dịch breakout dựa trên mức giá này

**Logic thoát lệnh:**

- TP/SL cố định

**Quản lý rủi ro:**

- Rủi ro cao (mặc định 4.5%/lệnh)
- Mảng hệ số rủi ro theo cấu hình: `gStandardRisk`, `gTwoSL`
- Hệ số lot theo SL (Standard, 1 SL, 2 SL)
- Lưu dữ liệu Balance vào file local

**Tính năng đặc biệt:**

- **Input dành riêng cho Prop Firm:** `InpChallengePhase`
- Hệ thống phân bổ rủi ro theo giai đoạn challenge
- Source code lớn (~26K dòng bao gồm include files)

**Thư viện liên quan:** [`MidNightAngel/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/MidNightAngel)

---

### 12. NYMidnightBreak (MQL5)

> [!TIP]
> Phiên bản breakout nửa đêm New York — cùng kiến trúc với MidNightAngel nhưng nhắm phiên NY.

**📁 File:** [`NYMidnightBreak.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/NYMidnightBreak.mq5)

| Thuộc tính           | Chi tiết                            |
| -------------------- | ----------------------------------- |
| **Loại chiến lược**  | Breakout nửa đêm New York (EST/EDT) |
| **Chỉ báo sử dụng**  | Không — Price Action / Time-based   |
| **Bộ lọc thời gian** | Có — tính toán midnight NY          |

**Logic vào lệnh:**

- Tương tự MidNightAngel nhưng nhắm vào giờ mở cửa nửa đêm New York
- Xác lập baseline price cho giao dịch breakout

**Logic thoát lệnh:**

- TP/SL cố định

**Quản lý rủi ro:**

- Cùng cấu trúc rủi ro với MidNightAngel (4.5%, scaling SL)
- Enum vị thế: Standard, 1-SL, 2-SL
- Theo dõi balance qua file

**Thư viện liên quan:** [`NYMidnightBreak/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/NYMidnightBreak)

---

### 13. TheChallenger (MQL5)

> [!IMPORTANT]
> EA đa chiến lược với Global Drawdown Watcher — thiết kế tối ưu cho thử thách Prop Firm.

**📁 File:** [`TheChallenger.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/TheChallenger.mq5)

| Thuộc tính           | Chi tiết                                    |
| -------------------- | ------------------------------------------- |
| **Loại chiến lược**  | Multi-Strategy / Volatility-based (ATR)     |
| **Chỉ báo sử dụng**  | ATR (`CiATR`, period + multiplier cấu hình) |
| **Bộ lọc thời gian** | Có — Day / Night / Both / 24×5              |

**Logic vào lệnh:**

- Sử dụng ATR, `InpMinCandleLenght`, và `InpCandleWickPercent` để lọc nến
- Phát hiện nến momentum hoặc nến kiệt sức (exhaustion candles)
- Logic chi tiết nằm trong `EntriesManager.mqh`

**Logic thoát lệnh:**

- SL/TP: Cố định hoặc tự động
- Tính SL theo points hoặc theo giá
- Theo dõi drawdown khẩn cấp

**Quản lý rủi ro:**

- Lot cố định hoặc Auto (% Balance / Equity / Free Margin)
- Kiểm tra Max Spread, Slippage trước khi vào lệnh
- **Global Drawdown Watcher** (`InpActivateRiskWatcher`): Tự đóng TẤT CẢ vị thế nếu Equity giảm dưới `InpMaxDrawdown` % so với Balance

**Tính năng đặc biệt:**

- Kiểm tra an toàn tham số trước khi giao dịch
- Hỗ trợ nhiều chế độ thời gian giao dịch
- Cơ chế bảo vệ drawdown toàn cục — lý tưởng cho FTMO, The5ers

**Thư viện liên quan:** [`TheChallenger/`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Include/Nkanven/TheChallenger)

---

### 14. TrendlinesEA (MQL5)

> [!IMPORTANT]
> EA bán tự động — người dùng vẽ trendline, EA tự giao dịch khi giá phá vỡ. Source code lớn nhất (~47K dòng).

**📁 File:** [`TrendlinesEA.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/TrendlinesEA.mq5)

| Thuộc tính           | Chi tiết                                        |
| -------------------- | ----------------------------------------------- |
| **Loại chiến lược**  | Trendline Breakout — Bán tự động                |
| **Chỉ báo sử dụng**  | Trendline do người dùng vẽ tay, RSI/MA tùy chọn |
| **Bộ lọc thời gian** | Tùy chọn                                        |

**Logic vào lệnh:**

- EA theo dõi các đường xu hướng (trendline) được vẽ tay trên biểu đồ
- Trendline phải tuân theo quy ước đặt tên:
  - Tên bắt đầu bằng **"BUY"**: Kích hoạt mua khi giá cắt lên trên
  - Tên bắt đầu bằng **"SELL"**: Kích hoạt bán khi giá cắt xuống dưới
  - Tên bắt đầu bằng **"CLOSE"**: Đóng vị thế khi giá cắt qua
- Nhiều trendline có thể hoạt động đồng thời
- Hỗ trợ cả chế độ Breakout và Bounce

**Logic thoát lệnh:**

- Trendline đặt tên "CLOSE" kích hoạt đóng vị thế
- SL/TP cố định
- Trailing Stop
- Đóng thủ công qua panel

**Quản lý rủi ro:**

- Lot size theo % rủi ro
- Giới hạn vị thế tối đa / trendline
- Bộ lọc Spread

---

### 15. MuzzlingAlligatorWatcher (MQL4 & MQL5)

> [!NOTE]
> EA cảnh báo tín hiệu (không tự giao dịch) — theo dõi Alligator "ngủ" rồi "thức dậy", gửi thông báo Telegram.

**📁 Files:**
[`MuzzlingAlligatorWatcher.mq4`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL4/Experts/Nkanven/MuzzlingAlligatorWatcher.mq4) · [`MuzzlingAlligatorWatcher.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/MuzzlingAlligatorWatcher.mq5)

| Thuộc tính           | Chi tiết                                        |
| -------------------- | ----------------------------------------------- |
| **Loại chiến lược**  | Trend Following / Counter-Trend Signal Detector |
| **Chỉ báo sử dụng**  | Bill Williams Alligator (SMMA 13/8/5), SMA 200  |
| **Bộ lọc thời gian** | Chỉ đánh giá khi nến mới mở                     |

**4 loại tín hiệu:**

| Tín hiệu                | Điều kiện                                                                      |
| ----------------------- | ------------------------------------------------------------------------------ |
| **Long Continuation**   | Giá > SMA 200, đóng trên 3 đường Alligator, nến trước dip vào vùng Alligator   |
| **Short Counter Trend** | Giá > SMA 200, Alligator cắt giảm, giá đóng dưới Alligator                     |
| **Short Continuation**  | Giá < SMA 200, đóng dưới 3 đường Alligator, nến trước spike vào vùng Alligator |
| **Long Counter Trend**  | Giá < SMA 200, Alligator cắt tăng, giá đóng trên Alligator                     |

**Tính năng đặc biệt:**

- Gửi cảnh báo trực tiếp tới **Telegram** qua Bot API (`WebRequest`)
- Vẽ mũi tên tín hiệu trên biểu đồ
- Đếm nến "muzzled" (Alligator đan xen) để lọc breakout mạnh

---

### 16. LotCalTrader (MQL4)

**📁 File:** [`LotCalTrader.mq4`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL4/Experts/Nkanven/LotCalTrader.mq4)

| Thuộc tính  | Chi tiết                                           |
| ----------- | -------------------------------------------------- |
| **Loại**    | Công cụ hỗ trợ — Tính lot size + One-Click Trading |
| **Chỉ báo** | Không                                              |

**Chức năng:**

- Giao dịch thủ công qua phím tắt (`B` = Buy, `S` = Sell)
- Đọc mức SL từ đường ngang "sl" trên biểu đồ
- Tự động tính lot size theo % rủi ro (Balance / Equity / Free Margin)
- TP tính theo tỷ lệ R:R (`InpTPMultiple`)
- Hiển thị thông tin rủi ro trực tiếp trên biểu đồ

---

### 17. Lotcal (MQL5)

**📁 File:** [`Lotcal.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/Lotcal.mq5)

| Thuộc tính  | Chi tiết                                                         |
| ----------- | ---------------------------------------------------------------- |
| **Loại**    | Công cụ hỗ trợ — Tính lot size (phiên bản MQL5 của LotCalTrader) |
| **Chỉ báo** | Không                                                            |

**Chức năng:**

- Phản ứng với sự kiện kéo đối tượng trên biểu đồ (`CHARTEVENT_OBJECT_DRAG`)
- Tính lot size cho mức SL xác định dựa trên % rủi ro cho phép
- Vẽ label trên biểu đồ hiển thị lot size và số tiền rủi ro

---

### 18. StarRiskCalculatorTrader (MQL5)

**📁 File:** [`StarRiskCalculatorTrader.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/StarRiskCalculatorTrader.mq5)

| Thuộc tính  | Chi tiết                                       |
| ----------- | ---------------------------------------------- |
| **Loại**    | Công cụ hỗ trợ — Phiên bản nâng cấp của LotCal |
| **Chỉ báo** | Không                                          |

**Chức năng:**

- Hỗ trợ TẤT CẢ loại lệnh: Market + Pending (Buy Stop, Sell Stop, Buy Limit, Sell Limit)
- Lot size theo $ cố định (`InpFixRiskAmount`) hoặc % tài khoản (`InpMaxLossPercent`)
- GUI trên biểu đồ hiển thị lot size, max risk, monetary risk
- Xử lý đặc biệt cho XAU (Gold) tick value

---

### 19. Telegram2MT4 (MQL4)

**📁 File:** [`Telegram2MT4.mq4`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL4/Experts/Nkanven/Telegram2MT4.mq4)

| Thuộc tính  | Chi tiết                              |
| ----------- | ------------------------------------- |
| **Loại**    | Trade Copier — Cầu nối Telegram → MT4 |
| **Chỉ báo** | Không                                 |

**Chức năng:**

- Liên tục đọc file `order.bin` (được tạo bởi script Telegram bên ngoài)
- Nếu file chứa "BUY"/"SELL" + "NOW" → gửi lệnh market ngay
- TP/SL lấy từ tín hiệu trong file
- Lot size tính theo % rủi ro / khoảng SL, fallback về lot cố định
- Tự xóa file sau khi đọc để tránh lệnh trùng
- Hỗ trợ prefix/suffix symbol (VD: "EURUSD" → "EURUSD.pro")

---

### 20. NewCandleAlert (MQL4 & MQL5)

**📁 Files:**
[`NewCandleAlert.mq4`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL4/Experts/Nkanven/NewCandleAlert.mq4) · [`NewCandleAlert.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/NewCandleAlert.mq5)

| Thuộc tính | Chi tiết                    |
| ---------- | --------------------------- |
| **Loại**   | Tiện ích — Cảnh báo nến mới |

**Chức năng:** Bật popup `Alert("New candle")` mỗi khi nến mới hình thành trên khung thời gian hiện tại.

---

### 21. Sessions (MQL5)

**📁 File:** [`Sessions.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/Sessions.mq5)

| Thuộc tính           | Chi tiết                                      |
| -------------------- | --------------------------------------------- |
| **Loại chiến lược**  | Multi-Session Range Breakout / Hiển thị phiên |
| **Chỉ báo sử dụng**  | Không — pure Price Action / Time-based        |
| **Bộ lọc thời gian** | Là cốt lõi — Á, London, NY                    |

**Chức năng:**

- Xác định và hiển thị nhiều phiên giao dịch (Á, London, NY) với thời gian cấu hình
- Tính High/Low cho mỗi phiên
- Giao dịch breakout của một phiên trong phiên tiếp theo

---

### 22. EA_Template_1.0 (MQL5)

**📁 File:** [`EA_Template_1.0.mq5`](file:///Users/vuongdinhtoan/Documents/MT4-MT5-Trading-EA-Collections/MQL5/Experts/Nkanven/EA_Template_1.0.mq5)

| Thuộc tính | Chi tiết                               |
| ---------- | -------------------------------------- |
| **Loại**   | Template OOP (Orchard Forex Framework) |

**Chức năng:** Mẫu EA hướng đối tượng. Sử dụng con trỏ tới các đối tượng Signal, Indicator, và TPSL Manager. Là skeleton để xây dựng EA mới.

---

## 📊 Ma Trận So Sánh Chiến Lược

### Theo phương pháp vào lệnh

| Phương pháp                  | EA                             |
| ---------------------------- | ------------------------------ |
| **Breakout vùng S/R**        | AreaBreaker                    |
| **Breakout phiên giao dịch** | AsianBreak, Sessions           |
| **Breakout nửa đêm**         | MidNightAngel, NYMidnightBreak |
| **Breakout vùng tích lũy**   | Dam Launch                     |
| **Breakout trendline**       | TrendlinesEA                   |
| **MA Crossover**             | GDeaLite                       |
| **MA Slope**                 | HighTension                    |
| **Ichimoku**                 | Equilibrium                    |
| **Nến liên tiếp + MA**       | CandleCount                    |
| **Alligator + SMA 200**      | MuzzlingAlligatorWatcher       |
| **ATR / Volatility**         | TheChallenger                  |
| **Grid / DCA**               | MAGrid, GeminiHedge, Gervis    |

### Theo quản lý rủi ro

| Tính năng                       | EA áp dụng                                    |
| ------------------------------- | --------------------------------------------- |
| **Lot size theo % rủi ro**      | Hầu hết tất cả EA giao dịch                   |
| **Martingale**                  | AreaBreaker (tùy chọn)                        |
| **DCA (Dollar Cost Averaging)** | Gervis, GeminiHedge, CandleCount              |
| **Grid lệnh chờ**               | MAGrid, GeminiHedge                           |
| **Basket Profit (đóng giỏ)**    | GeminiHedge, MAGrid                           |
| **Global Drawdown Watcher**     | TheChallenger                                 |
| **Prop Firm Risk Scaling**      | MidNightAngel, NYMidnightBreak, TheChallenger |

### Theo bộ lọc thời gian

| Bộ lọc                     | EA áp dụng                                                            |
| -------------------------- | --------------------------------------------------------------------- |
| **Phiên Á**                | AsianBreak, Sessions                                                  |
| **Nửa đêm (Midnight)**     | MidNightAngel, NYMidnightBreak                                        |
| **Giờ giao dịch cấu hình** | AreaBreaker, Dam Launch, Equilibrium, GDeaLite, MAGrid, TheChallenger |
| **Day/Night/Both**         | CandleCount, TheChallenger, GeminiHedge                               |
| **Ngày trong tuần**        | Dam Launch                                                            |
| **Không có bộ lọc**        | HighTension, MuzzlingAlligatorWatcher                                 |

---

## 🌐 Phân Loại Theo Regime Thị Trường & Symbol

> [!NOTE]
> Phân loại theo 2 chiều: **Regime thị trường** (trạng thái thị trường phù hợp nhất) và **Symbol** (loại sản phẩm giao dịch khuyến nghị).
> Dựa trên phân tích source code thực tế — logic vào/thoát lệnh, chỉ báo, bộ lọc.

### 🗺️ Tổng Quan Regime × Symbol

| #   | EA                       | Regime tối ưu          | Symbol phù hợp                | Ghi chú                        |
| --- | ------------------------ | ---------------------- | ----------------------------- | ------------------------------ |
| 1   | AreaBreaker              | Trending → Breakout    | 🌍 Forex / 🥇 XAU             | Breakout vùng S/R + ZigZag     |
| 2   | AsianBreak               | Trending (sau sideway) | 🌍 Forex Majors               | Phụ thuộc phiên Á → London     |
| 3   | CandleCount              | Trending               | 🌍 Forex (EURUSD, USDCHF)     | Mặc định EURUSD.i + USDCHF.i   |
| 4   | Dam Launch               | Sideway → Breakout     | 🌍 Forex / 🥇 XAU             | Breakout vùng tích lũy         |
| 5   | Equilibrium              | Trending               | 🌍 Forex / 🥇 XAU             | Ichimoku + ATR thích ứng       |
| 6   | GDeaLite                 | Trending               | 🌍 Forex                      | MA Crossover kinh điển         |
| 7   | GeminiHedge              | Sideway / Ranging      | 🌍 Forex (EURUSD + USDCHF)    | Hedge 2 cặp nghịch tương quan  |
| 8   | Gervis                   | Sideway / Ranging      | 🌍 Forex                      | DCA khi giá đi ngược           |
| 9   | HighTension              | Trending               | 🌍 Forex                      | MA-Slope trend following       |
| 10  | MAGrid                   | Trending + Recovery    | 🌍 Forex                      | Grid theo hướng MA 200         |
| 11  | MidNightAngel            | Volatility Breakout    | 🌍 Forex Majors               | Prop Firm, breakout nửa đêm    |
| 12  | NYMidnightBreak          | Volatility Breakout    | 🌍 Forex (GBPUSD)             | Hardcode GBPUSD trong code     |
| 13  | TheChallenger            | Trending / Volatile    | 🌍 Forex / 🥇 XAU             | Multi-strategy, Prop Firm      |
| 14  | TrendlinesEA             | Tất cả (thủ công)      | 🌍 Forex / 🥇 XAU / 📈 Tất cả | Do trader vẽ trendline         |
| 15  | MuzzlingAlligatorWatcher | Sideway → Trending     | 🌍 Forex / 🥇 XAU             | Alligator "thức dậy"           |
| 16  | Sessions                 | Trending (theo phiên)  | 🌍 Forex Majors               | Multi-session breakout         |
| 17  | LotCalTrader             | —                      | 🌍 Tất cả                     | Công cụ tính lot               |
| 18  | Lotcal                   | —                      | 🌍 Tất cả                     | Công cụ tính lot (MQL5)        |
| 19  | StarRiskCalculatorTrader | —                      | 🌍 Tất cả / 🥇 XAU            | Xử lý đặc biệt Gold tick value |
| 20  | Telegram2MT4             | —                      | 🌍 Tất cả                     | Trade copier                   |
| 21  | NewCandleAlert           | —                      | 🌍 Tất cả                     | Tiện ích                       |
| 22  | EA_Template_1.0          | —                      | 🌍 Tất cả                     | Template                       |

### 🧠 Sơ Đồ Phân Loại Theo Regime

```mermaid
mindmap
  root((Regime Thị Trường))
    🟢 UPTREND
      GDeaLite["GDeaLite (MA Cross)"]
      HighTension["HighTension (MA Slope)"]
      Equilibrium["Equilibrium (Ichimoku)"]
      CandleCount["CandleCount (Momentum)"]
    🔴 DOWNTREND
      GDeaLite_d["GDeaLite (MA Cross)"]
      HighTension_d["HighTension (MA Slope)"]
      Equilibrium_d["Equilibrium (Ichimoku)"]
      CandleCount_d["CandleCount (Momentum)"]
    🟡 SIDEWAY → BREAKOUT
      AreaBreaker["AreaBreaker (ZigZag S/R)"]
      AsianBreak["AsianBreak (Session Range)"]
      DamLaunch["Dam Launch (Accumulation)"]
      MidNightAngel["MidNightAngel (Midnight)"]
      NYMidnightBreak["NYMidnightBreak (NY)"]
      Sessions["Sessions (Multi-session)"]
      Alligator["MuzzlingAlligator (Sleep→Wake)"]
    🔵 SIDEWAY / RANGING
      GeminiHedge["GeminiHedge (Grid Hedge)"]
      Gervis["Gervis (DCA)"]
      MAGrid["MAGrid (Grid + MA)"]
    ⚡ HIGH VOLATILITY
      TheChallenger["TheChallenger (ATR)"]
    🔧 ALL REGIMES
      TrendlinesEA["TrendlinesEA (Manual)"]
```

---

### 📈 Phân Tích Chi Tiết Theo Regime

#### 🟢🔴 Nhóm 1: TREND FOLLOWING (Uptrend & Downtrend)

> EA hoạt động tốt nhất khi thị trường có xu hướng rõ ràng (lên hoặc xuống).
> **Thất bại trong sideway** — tín hiệu giả nhiều, whipsaw liên tục.

| EA              | Cơ chế phát hiện Trend                      | Hoạt động trong Downtrend?     | Rủi ro Sideway                   |
| --------------- | ------------------------------------------- | ------------------------------ | -------------------------------- |
| **GDeaLite**    | Fast MA cắt Slow MA                         | ✅ Có (Short khi MA cắt xuống) | ⚠️ Cao — MA cross liên tục       |
| **HighTension** | Độ dốc MA (MA-Slope color)                  | ✅ Có (Slope đổi màu bearish)  | ⚠️ Cao — slope dao động          |
| **Equilibrium** | Ichimoku Kumo breakout + Tenkan/Kijun cross | ✅ Có (break dưới Kumo)        | 🟡 Trung bình — Kumo dày lọc bớt |
| **CandleCount** | N nến cùng hướng + vượt SMA                 | ✅ Có (N nến giảm + dưới SMA)  | ⚠️ Cao — nến đổi hướng liên tục  |

**Đặc điểm chung:**

- Tất cả đều **song hướng** (long & short) → hoạt động cả uptrend và downtrend
- SL/TP thường dựa trên ATR → tự điều chỉnh theo biến động
- **Kẻ thù lớn nhất:** Sideway / choppy market

#### 🟡 Nhóm 2: SIDEWAY → BREAKOUT (Tích lũy rồi phá vỡ)

> EA chờ giai đoạn sideway/tích lũy, sau đó giao dịch khi giá phá vỡ.
> **Tối ưu khi:** Sideway kéo dài → breakout mạnh.
> **Thất bại khi:** Breakout giả (false breakout) hoặc thị trường quá nhiễu (noise).

| EA                    | Vùng tích lũy                   | Trigger phá vỡ                   | Lọc breakout giả              |
| --------------------- | ------------------------------- | -------------------------------- | ----------------------------- |
| **AreaBreaker**       | Vùng S/R từ ZigZag              | Nến đóng ngoài vùng              | History check tránh vào lặp   |
| **AsianBreak**        | Biên độ phiên Á (High/Low)      | Buy Stop / Sell Stop ngoài range | OCO + thời gian hết hạn       |
| **Dam Launch**        | Chuỗi nến nhỏ trong biên độ hẹp | Nến mạnh phá vỡ (body > min)     | Spread filter + History check |
| **MidNightAngel**     | Giá mở cửa nửa đêm              | Breakout khỏi mức midnight       | Spread check + Risk scaling   |
| **NYMidnightBreak**   | Giá mở cửa nửa đêm NY           | Breakout khỏi mức midnight NY    | Tương tự MidNightAngel        |
| **Sessions**          | Biên độ phiên (Á/London/NY)     | Breakout phiên sau               | Multi-session validation      |
| **MuzzlingAlligator** | Alligator "ngủ" (đan xen)       | Alligator "thức" + giá vượt ra   | Đếm nến muzzled tối thiểu     |

**Đặc điểm chung:**

- **Cần giai đoạn sideway trước** — không vào lệnh trong trending liên tục
- Hiệu quả nhất tại **biên giao giữa sideway và trending**
- Hầu hết dùng **pending orders** (Buy Stop / Sell Stop) thay vì market order

#### 🔵 Nhóm 3: SIDEWAY / RANGING (Grid & DCA)

> EA kiếm lời từ biến động trong vùng giá dao động.
> **Tối ưu khi:** Thị trường sideway, giá dao động trong range.
> **RỦI RO CỰC CAO khi trending mạnh** — DCA/Grid sẽ liên tục mở thêm lệnh theo hướng thua.

| EA              | Cơ chế kiếm lời                           | Tự vệ khi trend mạnh              | Mức rủi ro |
| --------------- | ----------------------------------------- | --------------------------------- | ---------- |
| **GeminiHedge** | Hedge 2 cặp nghịch tương quan + Basket TP | Max callback levels               | 🔴 Rất cao |
| **Gervis**      | DCA khi giá đi ngược + MA filter          | Max DCA levels + MA trend         | 🟠 Cao     |
| **MAGrid**      | Grid lệnh chờ theo hướng MA               | Đóng tất cả khi giá vượt MA ngược | 🟠 Cao     |

> [!WARNING]
> **MAGrid** tuy thuộc nhóm Grid nhưng có **trend filter (MA 200)** — chỉ mở grid theo hướng trend. Khi giá đảo chiều vượt MA, đóng tất cả. Điều này giúp nó hoạt động tốt hơn trong trending nhẹ so với grid thuần túy.

#### ⚡ Nhóm 4: HIGH VOLATILITY / MULTI-REGIME

> EA thích ứng được với nhiều trạng thái thị trường hoặc cần biến động cao.

| EA                | Cách thích ứng                                            | Regime tối ưu       |
| ----------------- | --------------------------------------------------------- | ------------------- |
| **TheChallenger** | ATR-based entries/exits, multi-strategy, drawdown watcher | Volatile trending   |
| **TrendlinesEA**  | Trader tự vẽ trendline → EA chỉ thực thi                  | Bất kỳ (tùy trader) |

---

### 💱 Phân Loại Theo Symbol

#### 🥇 XAU / Gold

| EA                           | Mức phù hợp      | Lý do                                                    |
| ---------------------------- | ---------------- | -------------------------------------------------------- |
| **StarRiskCalculatorTrader** | ⭐⭐⭐ Tối ưu    | Code xử lý đặc biệt XAU tick value anomalies             |
| **AreaBreaker**              | ⭐⭐⭐ Tốt       | Vùng S/R mạnh trên Gold, ATR-based SL/TP tự điều chỉnh   |
| **Equilibrium**              | ⭐⭐⭐ Tốt       | Ichimoku phù hợp gold (có trend + mean reversion)        |
| **TheChallenger**            | ⭐⭐⭐ Tốt       | ATR-based, tự điều chỉnh volatility cao của Gold         |
| **TrendlinesEA**             | ⭐⭐⭐ Tốt       | Gold respect trendline tốt                               |
| **Dam Launch**               | ⭐⭐ Khá         | Gold hay tích lũy trước breakout mạnh                    |
| **MuzzlingAlligator**        | ⭐⭐ Khá         | Alligator hoạt động tốt trên Gold                        |
| **HighTension**              | ⭐ Cẩn thận      | Cần điều chỉnh SL (mặc định 200 points quá nhỏ cho Gold) |
| **GeminiHedge**              | ❌ Không phù hợp | Thiết kế cho cặp Forex, không hỗ trợ Gold                |
| **MAGrid**                   | ⚠️ Rủi ro        | Grid trên Gold cực kỳ nguy hiểm do volatility cao        |

#### 🌍 Forex — Majors (EURUSD, GBPUSD, USDJPY...)

| EA                  | Mức phù hợp   | Lý do                                                |
| ------------------- | ------------- | ---------------------------------------------------- |
| **AsianBreak**      | ⭐⭐⭐ Tối ưu | Thiết kế cho phiên Á → London breakout trên Forex    |
| **Sessions**        | ⭐⭐⭐ Tối ưu | Multi-session breakout là chiến lược Forex kinh điển |
| **NYMidnightBreak** | ⭐⭐⭐ Tối ưu | Hardcode `GBPUSD` trong source code                  |
| **MidNightAngel**   | ⭐⭐⭐ Tối ưu | Midnight breakout phổ biến cho Forex majors          |
| **GDeaLite**        | ⭐⭐⭐ Tốt    | MA Cross hoạt động tốt trên Forex trending           |
| **HighTension**     | ⭐⭐⭐ Tốt    | MA-Slope thích hợp cho biến động vừa phải            |
| **CandleCount**     | ⭐⭐⭐ Tốt    | Mặc định EURUSD.i + USDCHF.i                         |
| **GeminiHedge**     | ⭐⭐⭐ Tốt    | Mặc định EURUSD + USDCHF (nghịch tương quan)         |
| **Gervis**          | ⭐⭐⭐ Tốt    | DCA phù hợp Forex có range                           |
| **MAGrid**          | ⭐⭐ Khá      | Grid + MA filter, cẩn thận với cặp volatile          |

#### 🌍 Forex — Crosses & Exotics

| EA                | Mức phù hợp | Lý do                                         |
| ----------------- | ----------- | --------------------------------------------- |
| **AreaBreaker**   | ⭐⭐ Khá    | S/R breakout hoạt động, nhưng spread cao      |
| **Equilibrium**   | ⭐⭐ Khá    | Ichimoku ok nhưng cần kiểm tra spread         |
| **TheChallenger** | ⭐⭐ Khá    | ATR tự điều chỉnh, cần max spread filter      |
| **GeminiHedge**   | ❌ Cẩn thận | Chỉ thiết kế cho cặp nghịch tương quan cụ thể |

#### 📈 Indices (US30, NAS100, SPX500...)

| EA                | Mức phù hợp  | Lý do                                      |
| ----------------- | ------------ | ------------------------------------------ |
| **TrendlinesEA**  | ⭐⭐⭐ Tốt   | Trader tự vẽ, indices respect trendline    |
| **TheChallenger** | ⭐⭐ Khá     | ATR-based, cần điều chỉnh tham số          |
| **AreaBreaker**   | ⭐⭐ Khá     | S/R breakout phù hợp indices               |
| **GDeaLite**      | ⭐ Cẩn thận  | MA Cross cần điều chỉnh period cho indices |
| **MAGrid**        | ❌ Nguy hiểm | Grid trên indices rất rủi ro do gaps       |

---

### 📊 Ma Trận Regime × Symbol

```
                    │ Forex Majors │ Forex Cross │ XAU/Gold │ Indices │
────────────────────┼──────────────┼─────────────┼──────────┼─────────┤
UPTREND             │ GDeaLite     │ Equilibrium │ Equilib. │ Trend-  │
                    │ HighTension  │ TheChall.   │ TheChall │ linesEA │
                    │ CandleCount  │             │ AreaBr.  │         │
                    │ Equilibrium  │             │          │         │
────────────────────┼──────────────┼─────────────┼──────────┼─────────┤
DOWNTREND           │ GDeaLite     │ Equilibrium │ Equilib. │ Trend-  │
                    │ HighTension  │ TheChall.   │ TheChall │ linesEA │
                    │ CandleCount  │             │ AreaBr.  │         │
                    │ Equilibrium  │             │          │         │
────────────────────┼──────────────┼─────────────┼──────────┼─────────┤
SIDEWAY → BREAKOUT  │ AsianBreak   │ AreaBreaker │ AreaBr.  │ AreaBr. │
                    │ Sessions     │ Dam Launch  │ Dam L.   │ Trend-  │
                    │ MidNight     │             │ Muzzling │ linesEA │
                    │ NYMidnight   │             │          │         │
                    │ Dam Launch   │             │          │         │
                    │ Muzzling     │             │          │         │
────────────────────┼──────────────┼─────────────┼──────────┼─────────┤
SIDEWAY / RANGING   │ GeminiHedge  │ Gervis      │    ❌    │   ❌    │
                    │ Gervis       │             │          │         │
                    │ MAGrid       │             │          │         │
────────────────────┼──────────────┼─────────────┼──────────┼─────────┤
HIGH VOLATILITY     │ TheChall.    │ TheChall.   │ TheChall │ TheChall│
────────────────────┼──────────────┼─────────────┼──────────┼─────────┤
ALL (Manual)        │ TrendlinesEA │ TrendlinesEA│ Trend-   │ Trend-  │
                    │              │             │ linesEA  │ linesEA │
```

---

### 🎯 Khuyến Nghị Kết Hợp EA Theo Điều Kiện Thị Trường

#### Kịch bản 1: Forex Majors — Trending Market

```
Chính: GDeaLite hoặc HighTension (tín hiệu vào)
Hỗ trợ: MuzzlingAlligatorWatcher (xác nhận xu hướng qua Telegram)
Tiện ích: LotCalTrader / StarRiskCalculator (quản lý rủi ro)
```

#### Kịch bản 2: Forex Majors — Range / Session-Based

```
Chính: AsianBreak hoặc Sessions (breakout phiên)
Dự phòng: MidNightAngel (breakout nửa đêm)
Tiện ích: NewCandleAlert (thông báo nến mới)
```

#### Kịch bản 3: XAU/Gold — Trending

```
Chính: Equilibrium (Ichimoku + ATR thích ứng volatility cao)
Bổ sung: AreaBreaker (S/R breakout)
Tiện ích: StarRiskCalculatorTrader (xử lý tick value Gold)
```

#### Kịch bản 4: Prop Firm Challenge (FTMO, The5ers...)

> [!IMPORTANT]
> 3 EA được thiết kế đặc biệt cho Prop Firm:

```
Chính: MidNightAngel (có InpChallengePhase, risk scaling arrays)
Thay thế: TheChallenger (Global Drawdown Watcher — bảo vệ tài khoản)
Dự phòng: NYMidnightBreak (cùng logic, phiên NY)
```

| Tính năng Prop Firm     | MidNightAngel |   TheChallenger   | NYMidnightBreak |
| ----------------------- | :-----------: | :---------------: | :-------------: |
| Challenge Phase input   |      ✅       |        ❌         |       ❌        |
| Risk Scaling Arrays     |      ✅       |        ❌         |       ✅        |
| Global Drawdown Watcher |      ❌       |        ✅         |       ❌        |
| Daily Loss Limit        |      ❌       | ✅ (qua drawdown) |       ❌        |
| Balance Tracking File   |      ✅       |        ❌         |       ✅        |

#### Kịch bản 5: Forex — Sideway Recovery (Rủi ro cao)

> [!CAUTION]
> Chiến lược Grid/DCA có rủi ro cháy tài khoản nếu trend mạnh bất ngờ!

```
Chính: GeminiHedge (hedge 2 cặp EURUSD + USDCHF)
Thay thế: MAGrid (grid có trend filter MA 200)
Bổ sung: Gervis (DCA có MA filter)
```

---

### 📝 Ghi Chú Quan Trọng Về Symbol & Regime

> [!WARNING]
> **Về Symbol hardcoded:**
>
> - **NYMidnightBreak** — hardcode `GBPUSD` trong source code (dòng 40)
> - **GeminiHedge** — mặc định `EURUSD` + `USDCHF` (cấu hình được)
> - **CandleCount** — mặc định `EURUSD.i` + `USDCHF.i` (cấu hình được)
> - **Tất cả EA khác** — dùng `_Symbol` (symbol trên chart), chạy được trên bất kỳ sản phẩm nào

> [!TIP]
> **Về Regime detection:**
> Không EA nào trong bộ sưu tập có cơ chế tự động phát hiện regime thị trường. Trader cần tự đánh giá trạng thái thị trường và chọn EA phù hợp. Giải pháp nâng cao: kết hợp nhiều EA trên cùng tài khoản với magic number khác nhau.

---

## ⏱️ Phân Loại Chiến Lược Theo Khung Thời Gian (Time Frame)

> [!IMPORTANT]
> **Deep Review & Deep Thinking về Time Frame**:
> Trong MQL4/MQL5, việc gắn EA vào một Timeframe không chỉ đơn thuần là biểu đồ đang xem, mà chịu sự chi phối chặt chẽ từ:
>
> 1. **Kích thước SL/TP mặc định** (SL 20-50 pts = Scalping M1-M5; SL 100-300 pts = M15-H1; SL > 500 pts = H4-D1).
> 2. **Chu kỳ chỉ báo (Indicator Periods)** (VD: SMA 1000 trong `HighTension` trên M1 tương đương SMA ~16 giờ, nhưng trên H1 sẽ là 1000 giờ ~ 41 ngày).
> 3. **Cơ chế nến và tần suất kích hoạt** (Mỗi tick vs Chờ đóng nến `isNewCandle`).
> 4. **Tác động của Spread và Slippage** (Spread 15-20 points sẽ nuốt trọn lợi nhuận nếu chạy Scalping M1).

### 🗺️ Tổng Quan Phân Bổ Time Frame Của 22 EA

| #   | EA                           | Timeframe tối ưu  | Khung khả thi | Phong cách              | Cơ sở kỹ thuật từ Code                                                   |
| --- | ---------------------------- | ----------------- | ------------- | ----------------------- | ------------------------------------------------------------------------ |
| 1   | **AreaBreaker**              | **M15 – H1**      | M5 – H4       | Day / Swing Breakout    | ZigZag Depth=5, LookBack=50; SL/TP động theo ATR x3 hoặc S/R peaks       |
| 2   | **AsianBreak**               | **M5 – M15**      | M1 – M30      | Session Breakout        | Quét High/Low phiên Á (22:00-07:00), chờ breakout vào đầu phiên Âu       |
| 3   | **CandleCount**              | **M15 – H1**      | M5 – H4       | Momentum Day Trading    | Chuỗi `InpSameCandleCount=2` nến liên tiếp + Fast SMA(21)                |
| 4   | **Dam Launch**               | **M15 – H1**      | M5 – H4       | Volatility Breakout     | Vùng tích lũy "Dam" cần đủ số nến ổn định, tránh nhiễu nến M1            |
| 5   | **Equilibrium**              | **H1 – H4**       | M30 – D1      | Swing Trend / Reversion | Ichimoku (Tenkan/Kijun/Kumo) + ATR x3. Rất nhiễu dưới M30                |
| 6   | **GDeaLite**                 | **M15 – H1**      | M5 – H4       | Day Trading (Trend)     | Fast SMA(10) cắt Slow SMA(20), ATR(14) x3 SL                             |
| 7   | **GeminiHedge**              | **M15 – H1**      | M5 – M30      | Grid Hedge Recovery     | `InpBuyCallBack=100` pips, Basket TP, tránh biến động giật M1            |
| 8   | **Gervis**                   | **M15 – H1**      | M5 – H4       | DCA / Mean Reversion    | SMA(10), SSMA(200), TP mặc định 15 pts, SL ATR x3                        |
| 9   | **HighTension**              | **M1 – M5**       | M1 – M15      | Micro-Trend Following   | **SMA period = 1000** cực lớn (làm mượt nhiễu M1), SL 200 pts, TP 60 pts |
| 10  | **MAGrid**                   | **M15 – H1**      | M5 – H4       | Trend Grid              | SMA(200) định hướng trend + ATR(14) làm lưới lệnh chờ                    |
| 11  | **MidNightAngel**            | **M15 – H1**      | M5 – H1       | Session Breakout (Prop) | Breakout mốc giá 00:00, SL 200 pts, TP 60 pts (tương đương 6-20 pips)    |
| 12  | **NYMidnightBreak**          | **H1** (mặc định) | M15 – H1      | Session Breakout        | Code set cứng `tf = PERIOD_H1` và `GBPUSD`                               |
| 13  | **TheChallenger**            | **M15 – H1**      | M5 – H4       | Prop Firm Challenge     | ATR(14) x3, Min Candle Length 25.0, Wick% 75%, SL 200 / TP 60            |
| 14  | **TrendlinesEA**             | **M15 – H4**      | M1 – D1       | Semi-Auto Breakout      | Phụ thuộc vào khung thời gian trader kẻ Trendline                        |
| 15  | **MuzzlingAlligatorWatcher** | **H1 – H4**       | M15 – D1      | Swing Signal Alert      | Alligator (13/8/5) + SMA 200. Trên M1-M5 Alligator đan chéo liên tục     |
| 16  | **Sessions**                 | **M15 – H1**      | M5 – H4       | Multi-Session Breakout  | Vẽ và đánh breakout box các phiên Á / Âu / Mỹ                            |
| 17  | **LotCalTrader**             | **Mọi TF**        | M1 – MN       | Trade Panel / Assistant | Công cụ tính volume theo đường kẻ SL, độc lập TF                         |
| 18  | **Lotcal**                   | **Mọi TF**        | M1 – MN       | Risk Calculator         | Tương tác kéo thả chuột đồ họa                                           |
| 19  | **StarRiskCalculatorTrader** | **Mọi TF**        | M1 – MN       | Advanced Execution GUI  | Tính toán lot size và gửi lệnh mọi TF                                    |
| 20  | **Telegram2MT4**             | **Mọi TF**        | M1 – MN       | Signal Copier           | Nhận lệnh market từ Telegram, không phụ thuộc TF                         |
| 21  | **NewCandleAlert**           | **M15 – D1**      | M1 – MN       | Alert Tool              | Báo chuông mỗi khi mở nến mới                                            |
| 22  | **EA_Template_1.0**          | **Mọi TF**        | M1 – MN       | OOP Framework           | Template kiến trúc                                                       |

---

### 🧠 Sơ Đồ Phân Loại Theo Khung Thời Gian

```mermaid
mindmap
  root((Phân Loại Time Frame))
    ⚡ Scalping (M1 - M5)
      HighTension["HighTension (MA 1000, M1-M5)"]
      AsianBreak["AsianBreak (M5-M15 Session)"]
    🎯 Day Trading (M15 - H1)
      AreaBreaker["AreaBreaker (ZigZag S/R)"]
      GDeaLite["GDeaLite (SMA 10/20)"]
      DamLaunch["Dam Launch (Dam Breakout)"]
      Gervis["Gervis (SMA 10/200 + DCA)"]
      MAGrid["MAGrid (SMA 200 + ATR Grid)"]
      CandleCount["CandleCount (2 Candles + SMA 21)"]
      MidNightAngel["MidNightAngel (Midnight Break)"]
      NYMidnightBreak["NYMidnightBreak (NY Midnight H1)"]
      TheChallenger["TheChallenger (ATR Day Trade)"]
      GeminiHedge["GeminiHedge (Grid Hedge M15-H1)"]
      Sessions["Sessions (Session Box)"]
    🌊 Swing Trading (H4 - D1)
      Equilibrium["Equilibrium (Ichimoku + ATR)"]
      MuzzlingAlligatorWatcher["MuzzlingAlligator (Alligator + SMA 200)"]
      TrendlinesEA["TrendlinesEA (H1-H4 Key Levels)"]
    🛠️ Agnostic (Mọi Khung Giờ)
      LotCalTrader["LotCalTrader / Lotcal"]
      StarRiskCalculatorTrader["StarRiskCalculatorTrader"]
      Telegram2MT4["Telegram2MT4"]
      NewCandleAlert["NewCandleAlert"]
      EA_Template_1_0["EA_Template_1.0"]
```

---

### 🔬 Phân Tích Chuyên Sâu Từng Nhóm Time Frame

#### ⚡ 1. Nhóm Scalping (M1 – M5)

- **Đặc thù thuật toán**: Cần phản ứng cực nhanh với micro-structure của giá.
- **EA tiêu biểu**:
  - **`HighTension`**: Điểm độc đáo trong code là thiết lập `InpPeriods = 1000` cho đường Moving Average kết hợp chỉ báo `MA-Slope`. Trên M1, 1000 nến tương đương chu kỳ ~16.6 giờ — tạo ra một đường trung bình siêu mượt lọc bỏ hoàn toàn nhiễu sóng tích tắc của M1 nhưng vẫn bắt được độ dốc đảo chiều siêu sớm. SL cố định 200 pts (2 pips trên 5-digit) và TP 60 pts thể hiện rõ bản chất Scalp nhanh rút gọn.
  - **`AsianBreak`**: Mặc dù biên độ lấy từ cả phiên Á, nhưng điểm kích hoạt lệnh Stop và quan sát nến phản ứng tại biên Box tối ưu nhất trên M5 để giảm độ trễ trượt giá (slippage).

> [!WARNING]
> Khi chạy EA nhóm Scalping trên M1-M5:
>
> - Phải dùng tài khoản **ECN / Raw Spread** (Spread = 0.0 - 0.2 pips).
> - Cài đặt `InpMaxSpread` trong code không được vượt quá 10-15 points.

---

#### 🎯 2. Nhóm Day Trading (M15 – H1) — _Chiếm đa số (65%)_

- **Đặc thù thuật toán**: Cân bằng tối ưu giữa việc giảm thiểu độ nhiễu (noise) của thị trường và duy trì tần suất lệnh đủ dày (1–3 lệnh/ngày). Hầu hết các EA theo trường phái Breakout và Grid/DCA trong bộ sưu tập đều hội tụ tại đây.
- **Chi tiết kỹ thuật**:
  - **`GDeaLite` (M15-M30)**: Fast SMA(10) và Slow SMA(20). Nếu chạy H4 thì MA 10/20 quá trễ; nếu chạy M1 thì giao cắt giả liên tục. M15/M30 mang lại tỷ lệ Winrate cao nhất cho Golden Cross.
  - **`MidNightAngel` & `NYMidnightBreak` (M15-H1)**: Giao dịch breakout mốc nửa đêm. Cần nến M15-H1 đóng cửa rõ ràng bên ngoài vùng giằng co ban đầu để xác nhận lực đẩy thật sự của Big Boys khi vào phiên.
  - **`TheChallenger` (M15-H1)**: Bộ lọc nến `InpMinCandleLenght = 25.0` và `InpCandleWickPercent = 75` kết hợp ATR(14) đo lường độ dài thân nến và bóng nến. Trên M15/H1, các thông số này phản ánh chính xác nến đảo chiều pinbar/marubozu thực tế.
  - **`MAGrid` & `Gervis` (M15-H1)**: Khoảng cách rải lưới Grid/DCA cần nến M15-H1 để có biên độ hồi phục (Mean Reversion). Rải lưới trên M1 dễ bị bão giá (one-way trend) nuốt sạch tài khoản trước khi kịp pullback.

---

#### 🌊 3. Nhóm Swing Trading (H4 – D1)

- **Đặc thù thuật toán**: Giữ lệnh từ nhiều giờ đến nhiều ngày, bắt các con sóng lớn theo chu kỳ kinh tế và xu hướng vĩ mô.
- **EA tiêu biểu**:
  - **`Equilibrium` (H1-H4-D1)**: Dựa trên hệ thống Ichimoku Kinko Hyo (Tenkan 9, Kijun 26, Senkou Span B 52). Về mặt nguyên lý, Ichimoku được sáng tạo riêng cho biểu đồ nến ngày (D1) và tuần (W1). Khi chuyển vào MT5, Ichimoku hoạt động chuẩn xác nhất từ H1 trở lên; dưới H1 mây Kumo sẽ bị xuyên thủng liên tục (fake breakout).
  - **`MuzzlingAlligatorWatcher` (H1-H4)**: Chỉ báo Williams Alligator (13/8/5) kết hợp SMA 200. Logic đếm số nến Alligator "ngủ" (muzzled) trước khi "mở hàm săn mồi" chỉ mang lại giá trị thống kê cao khi tích lũy trên H1/H4 (tích lũy nhiều ngày).

---

### 📊 Ma Trận Khung Thời Gian × Loại Chiến Lược

| Loại chiến lược        | M1 - M5 (Scalp) | M15 - M30 (Intraday) |      H1 (Day Trade)       |  H4 - D1 (Swing)  |
| ---------------------- | :-------------: | :------------------: | :-----------------------: | :---------------: |
| **Trend Following MA** |   HighTension   |       GDeaLite       |   GDeaLite, CandleCount   |    Equilibrium    |
| **Ichimoku / S/R**     |  ❌ Quá nhiễu   |     AreaBreaker      |        AreaBreaker        |    Equilibrium    |
| **Session Breakout**   |   AsianBreak    | AsianBreak, Sessions | MidNightAngel, NYMidnight |   ❌ Hết phiên    |
| **Grid & DCA**         | ❌ Nguy cơ cháy | Gervis, GeminiHedge  |      MAGrid, Gervis       |    ❌ Đọng vốn    |
| **Price Action Alert** |  ❌ Spam alert  |  MuzzlingAlligator   |     MuzzlingAlligator     | MuzzlingAlligator |
| **Manual / Trendline** |  TrendlinesEA   |     TrendlinesEA     |       TrendlinesEA        |   TrendlinesEA    |

---

### 💡 Khuyến Nghị Cấu Hình Time Frame Thực Chiến

1. **Chạy tài khoản Quỹ (Prop Firm - FTMO, MFF, The5ers)**:
   - Sử dụng **`TheChallenger`** hoặc **`MidNightAngel`** trên khung **M15 hoặc H1**.
   - _Lý do_: Tránh nhiễu trượt giá của M1-M5 làm vi phạm Daily Drawdown (5%), đồng thời không giữ lệnh qua đêm quá lâu như H4 để giảm rủi ro Swap và Gap thị trường.

2. **Chạy tài khoản Cá Nhân tối ưu Lợi nhuận/Rủi ro**:
   - Sử dụng **`Equilibrium`** trên khung **H1/H4** cho các sản phẩm Trend mạnh như **XAUUSD / GBPJPY**.
   - Kết hợp **`AreaBreaker`** trên khung **M30** để đón các pha bứt phá vùng kháng cự hỗ trợ cứng.

3. **Cảnh báo khi chạy EA Grid / DCA (`MAGrid`, `Gervis`, `GeminiHedge`)**:
   - Tuyệt đối **KHÔNG** chạy ở khung **M1 hoặc M5**.
   - Khung tối thiểu an toàn là **M15 hoặc H1**, giúp lưới ATR có đủ độ rộng co giãn khi có tin tức mạnh phóng đi một chiều.

---

## 🏗️ Kiến Trúc & Thư Viện Dùng Chung

```mermaid
graph TD
    subgraph "Framework chung"
        EB["ExpertBase.mqh"]
        FW["Framework.mqh"]
        LG["logger.mqh"]
    end

    subgraph "Thư viện chia sẻ DL_*"
        DL_E["DL_EntriesManagement"]
        DL_L["DL_LotSizeCal"]
        DL_H["DL_CheckHistory"]
        DL_O["DL_CheckOperationHours"]
        DL_T["DL_TradingBoundaries"]
    end

    subgraph "EA sử dụng DL_*"
        DAM["Dam Launch"]
        EQ["Equilibrium"]
    end

    DAM --> DL_E
    DAM --> DL_L
    DAM --> DL_T
    EQ --> DL_E
    EQ --> DL_L
    EQ --> DL_O

    subgraph "EA độc lập"
        AB["AreaBreaker (A_*)"]
        TC["TheChallenger"]
        GV["Gervis"]
        HT["HighTension"]
        MG["MAGrid"]
        GH["GeminiHedge"]
        MA["MidNightAngel"]
    end

    TC --> EB
    GV --> EB
```
