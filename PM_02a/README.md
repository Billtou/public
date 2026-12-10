### 2026/12/10 v3.6.3 Update
- 修正 **電價單價與級距設定在斷電 / 重開機 / OTA 後會變回出廠預設值** 的問題：`(Taipower) Energy Threshold 1~5` 及各級距夏月／非夏月單價，現在會記住使用者在 HA 修改後的數值。
  - 注意：舊版從未儲存這些數值，更新後第一次開機會是出廠預設值；若您曾自行調整單價或級距，請更新後再設定一次。
- 手動更新：https://raw.githubusercontent.com/Billtou/public/main/PM_02a/firmware-we/automate-pm-02a.ota_we_3.6.3.bin

### 2026/12/10 v3.6.2 Update
- 修正 **HA 日誌出現「state class ... is impossible」警告**：新版 Home Assistant 會檢查 `device_class` 與 `state_class` 的組合，不符合的感測器無法產生長期統計。已修正：
  - `Ch1 Energy` / `Ch2 Energy`：`measurement` → `total_increasing`（累計電能，可正常產生長期統計並選入能源面板）。
  - `2 Way Power` / `2 Way Current`：`total_increasing` → `measurement`（即時功率／電流）。
  - `(Taipower) Count Power Cost`：`total_increasing` → `total`（金額類只能用 `total`，能源面板「追蹤總成本的實體」仍可選取）。
- 更新後 HA 可能在 **開發者工具 > 統計** 提示「修復統計資料」，依提示處理一次舊資料即可。
- 修正 **`Auto Reset Mode`（自動歸零）斷電或 OTA 後會自動變回 OFF** 的問題：改為預設 **ON**，並記住使用者設定（關閉後斷電/OTA 仍保持關閉）。
  - 注意：舊版從未儲存此開關狀態，更新後第一次開機會是 ON；不需要自動歸零的使用者請再手動關閉一次。
- 內部：Flash 模式設定改用 ESP-IDF 原生寫法（DIO），移除編譯時的無效設定警告；功能無變化。

### 2026/12/07 v3.6.1 Update
- 修正 **Current DateTime 在 HA 顯示「不可用」**：新版 Home Assistant 不允許唯讀 sensor 使用 `entity_category: config`，會拒絕加入該實體。已改為 `diagnostic`。
- 新增 **Home Assistant 備援時間來源**：NTP（UDP 123）被路由器/防火牆擋住時，HA 一連上即把系統時鐘設好，`Current DateTime`、計費與自動歸零照常運作；NTP 之後通了會自動接手校正。

### 2026/11/27 v3.6 Update
- **網線 / WiFi 自動雙切**：單一韌體同時支援網線與 WiFi，不再分 OTA 資料夾。
  - 網線優先：插上網線即自動關閉 WiFi（含熱點）。
  - 網線拔除 / 斷線：自動開啟 WiFi 連回原本設定的 SSID；30 秒內連不上才會跳出熱點 `automate-pm-02a-xxxxxx` 供重新配網。
  - 停電復電：WiFi 路由器晚點才恢復也沒關係，設備會持續重試並自動連回，熱點隨之關閉。
- 移除 HA 內 `Firmware Type`（WiFi/Ethernet）選單與 `Firmware Update` 按鈕，OTA 統一讀取 `firmware-we`。
- 修正 `Ch1/Ch2 Energy Daily` 未連 HA 時不會每日歸零、累積不清的問題；手動 Reset 按鈕現在也會一併清除 Daily。
- 實體按鈕：長按 5 秒放開＝重開機；長按 10 秒（LED 熄滅後）放開＝出廠重置（含清除 WiFi 設定）。
- **新增保存最近 3 次計費週期紀錄**：每次歸零（手動按 `TaiPower Count Manual Reset` 或自動歸零）時，自動把該期的總度數、累計電費與歸零日期封存，HA 會多出 9 個實體：
  - `(Taipower) Prev1 kWh` / `Prev1 Cost` / `Prev1 Reset Date`（最近一期）
  - `(Taipower) Prev2 ...`（前兩期）、`(Taipower) Prev3 ...`（前三期）
  - 紀錄存在設備 flash 內，斷電不會遺失；新裝置或剛出廠重置時顯示 `—` / 0，要等第二次歸零起才有完整一期可封存。

### 2026/1/3 v3.3 Update
- 更新2025/10/1日實施的電價計費標準。
- [前往明細表](https://github.com/Billtou/public/blob/main/PM_02a/README.md#%E7%9B%AE%E5%89%8D%E5%8F%B0%E9%9B%BB%E4%B8%80%E8%88%AC%E6%B0%91%E7%9C%BE%E8%A8%88%E8%B2%BB%E8%A1%A82025101)

# AUTOMATE PM-02 2路入戶總電力
## 接入自家網路(WIFI)
### 不插網線上電，稍待約 30 秒手機靠近設備找wifi熱點 automate-pm-02a-xxxxxx，接入後手機切換到瀏覽器輸入192.168.4.1即可指定自家wifi與密碼，HA會自動找到設備。
## 接入自家網路(網線)
### 上電插上網線即可，插上網線時 WiFi 與熱點會自動關閉（v3.6 起同一韌體自動雙切，拔掉網線會自動切回 WiFi）。

# 安裝線路與順序
### 1. 斷電施作
### 2. 接上L，N線上電連接網線或WIFI (v3.6 起同一韌體自動雙切，不需更換韌體)
### 3. 所有線路都連接完成接入HA之後，最後最後才鉤CT鉤環 (順序不對會有高頻聲音)
![Mosquitto_broker](/PM_02/image/pm_02_11.JPG)
*若不熟悉水電方面，建議諮詢專業水電師傅*
# HA裡面的運用介紹
## 安裝"計算電費整合插件"
前置作業，先安裝網友撰寫的能源插件 HACS > 搜尋 Taipower 並安裝它 (HA須重開機才會生效)，然後在 設定  > 裝置與服務  > 新增整合  >   搜尋 Taipower 填入作為計算的entity以及最近一次抄表日。 因應產品跌代，entity名稱可能略有差異

![Mosquitto_broker](/wt32_electricity/image/214920.png)

### 修改entity 名稱 (改名稱就好不須改實體ID)

進入TaiPower Bimonthly Energy Cost 插件會有2個實體，建議改成"電費單價" 以及 "累計費用" 方便辨識。

![Mosquitto_broker](/wt32_electricity/image/112313.png)

### 設定HA能源面板

設定  >  儀錶板  > 能源  依序填入必要entity即可。

![Mosquitto_broker](/wt32_electricity/image/112914.png)
![Mosquitto_broker](/wt32_electricity/image/214521.png)

## 計費週期歸零

可自行在HA裡面的自動化指定特定時間按下這兩個button做週期開始的歸零動作，方法有很多種可網路搜尋參考。
![Mosquitto_broker](/wt32_electricity/image/110341.png)

## 設備自帶自動化計費週期歸零 (bate)
一般家用計費期間約2個月為一個週期，可以看一下繳費通知單上有寫，下圖是我家的範例

![Mosquitto_broker](/wt32_electricity/image/68D1224C2C0A.jpg)

可以看出來我家可能是雙月的月初抄表的，所以在esphome裡面的設定內打開自動歸零模式並選擇雙月以及日期1即可。
** 此功能還沒經過長期間的驗證，目前是bate版本，若有發現問題或錯誤請告知修改程序碼。
** 注意若家裡是雙月份月底抄表的，日期要選28號。 **

![Mosquitto_broker](/wt32_electricity/image/114753.png)

*PM-02已將奇數月改為"Odd_Months" 偶數月改為 "Even_Months"，其餘不變*
## 附錄A ，做一個可以即時計算每小時電費的sensor

    template:
      - sensor:
          - name: hour_power_cost
            unique_id: 1f3bfe9e-8042-46a5-9ce5-f1a9fd197ec4
            state: "{{((states.sensor.wt32_electricity_2_way_power.state|float)/1000 *(states.sensor.sensor_wt32_electricity_2_way_energy_kwh_cost.state|float))|round(1)}}"
            unit_of_measurement: "$"

## 附錄B.手動建立所有相關實體方式(適用特殊計價方式或三階段電價或營業用電價等等)

## 目前台電一般民眾計費表(2025/10/1)

![Mosquitto_broker](/electricity_meter_pro_20way/image/10-1-power-price.JPG)

## 自製計費標準(依據Taipower-Bimonthly-Energy-Cost-homeassistant) 全手動方式產生的 sensor entity

參考來源 https://github.com/cnstudio/Taipower-Bimonthly-Energy-Cost-homeassistant/blob/main/Docs/old_manual_readme.md


## energy_template.yaml檔案說明

* 建議檔案放在 HA 資料夾中的\config\packages\

## HA重開機會產生以下sensor entity

 sensor.taipower_energy  手動建立 "功耗表" 實體
 
 sensor.ct_01 ~ 18_energy  手動建立10路CT "功耗表" 實體
 
 sensor.count_kwh_cost  每度電累進電價單價
 
 sensor.count_power_cost 計費區間累計電費
 
 sensor.realtime_hour_cost 即時每小時用電費預估
