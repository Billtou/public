<p align="center">
<a href="https://youtu.be/D2HANSsH-94" title="漫畫安裝教學影片（ESPHome 版）(點擊在 YouTube 開啟)">
  <img src="https://img.youtube.com/vi/D2HANSsH-94/mqdefault.jpg" width="320" alt="漫畫安裝教學影片（ESPHome 版）">
</a>
<br>
▶️ <a href="https://youtu.be/D2HANSsH-94"><b>漫畫安裝教學影片（ESPHome 版）</b></a>
</p>

## 裝潢期定位時
- 若還沒有建立wifi或智能環境但需要模擬人感詹測範圍找出安裝的甜蜜點以利木工定位可參考下列說明。
- 把產品固定於預計擺放的位置與角度，小針戳一下面板小孔會開始讀秒10秒鐘，此時請遠離雷達範圍，聽到短促音開始背景偵測靜待約莫1分鐘左右當第二次短促音響起就設置成功。
-  [原廠人體感偵測器app介紹](https://github.com/Billtou/public/tree/main/Motion_One_Plus/HLKRadarTool)
## 使用說明
### 重置 wifi
- 按一下背景偵測，長按5秒重開，10秒重置進入連網模式

![a重置](/Motion_One_Plus/ESPHome/image/motion_one_plus_3.jpg)

### 接入網路
- 進入連網模式後手機搜尋產品發出的熱點 motionone-plus-xxxxxx 連接後靜待幾秒會跳出輸入wifi SSID 與密碼的畫面，或手動切換到瀏覽器輸入192.168.414即可。
### 接入 HA
- 連網成功HA會自動發現導入即可
### 開始使用步驟

![a重置](/Motion_One_Plus/ESPHome/image/motion.JPG)

- 接入wifi
- 開啟後台ip網頁或接入HA於ESPHome中找到設備頁面
- 將產品固定在預計的位置並調好角度(電源線固定好避免晃動)
- 保持雷達涵蓋範圍沒有干擾物
- 離開現場按下 "動態背景偵測"鍵(此時會有警示蜂鳴器聲音)
- 稍待片刻當第二次蜂鳴器響起代表完成。
- 開始使用或調整角度再次 "動態背景偵測" 按下....
     
### 重點提醒
- 重點提醒: 主要判斷偵測實體是 "Presence人在感應" 這個實體，他會參照現場光照度設置參數決定是否有效，若不需要光照判斷請選off。
- 光照度調整步驟: 選擇判斷 "光照模式" 條件打開 "工程模式" 後 "Lighte光照度" 開始顯示現場照度，依據該照度調整 "光照度臨界值" 來作為是否判斷有人的依據。
- 例如光照低於20人在感應偵測到有人才生效等。
- "距離閘道分辨率" 乘以 "最大距離閘道" 等於最遠偵測距離。 "距離閘道分辨率" 乘以 "最小距離閘道" 等於最近偵測距離，這兩個數據 "涵蓋的範圍" 就是雷達偵測有效距離。

![a重置](/Motion_One_Plus/ESPHome/image/motion_one_plus.JPG)

![a重置](/Motion_One_Plus/ESPHome/image/motion_one_plus_2.JPG)

### Motion One(LD2410) vs Plus(LD2412) 偵測範圍說明(請見綠色線條)

![a重置](/Motion_One_Plus/ESPHome/image/motion_2412_laser.JPG)

原廠雷達感應元件詳細說明  https://drive.google.com/drive/folders/17TAVgH5YI_6naA24dpjnJjm2v28alRPl?usp=sharing
