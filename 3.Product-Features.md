# 馬達藍牙遙控
> ### **`BLE-V7RC APP`**
APP 提供了兩個 Channel 與四個 Channel 控制的版本，分別可以控制兩個伺服馬達或是四個伺服馬達。
可相容於大部分的遙控車。您可以透過設定校正油門與方向的伺服馬達設定
![image](https://github.com/wang930510/portable-ChatGPT/assets/136217880/4232c339-5cee-47f0-96c5-441aa4103621)
**我們使用的模型是坦克:**
> 範例字串：SRT1000200015001500# 起始字串：SRT 上限：2000 (10進位) 中央：1500 (10進位) 下限：1000 (10進位)

> 圖形排列： 第一組4位數為左側水平控制，第二組4位數為左側垂直控制 第三組4位數為右側垂直控制，第四組4位數為右側水平控制
------------------------------------------
### **使用example**

[BLE - V7RC Car With Video Streaming](https://www.amebaiot.com/en/amebapro2-arduino-ble-v7rc/)

步驟:
1. Setup RTSP Streaming
2. 在ssid[]加入自己的wifi網路ssid，在pass[]中加入自己網路的密碼
3. 上傳到Ameba。 等待開發板連接到 Wi-Fi 網絡。 開發板的 IP 地址和網絡端口號將顯示在Serial Monitor中。![](https://www.amebaiot.com/wp-content/uploads/2023/01/ble/rtsp-v7rc-P04.png) (此圖為範例)
4.  打開V7RC APP，選擇“Control Centre”，NETWORK部分下，選擇“BLE”，單擊DEVICE，然後選擇AMEBA_BLE_DEV，然後單擊“LINK”按鈕連接到Ameba開發板  
![](https://www.amebaiot.com/wp-content/uploads/2023/01/ble/rtsp-v7rc-P11.png) (此圖為範例)
5. 若連接成功serial monitor會顯示成功連接的資訊即可開始遙控
---------------------------------------------------------------------------------------------------------
> ### **電路接腳**
![image](https://github.com/wang930510/portable-ChatGPT/assets/136217880/9a3a81e0-c637-4717-ab6b-11dddc852b54)
###
--------------------------------------------------------------------------------------------------
在輸入電源接上穩壓IC做為供應電源

定義接腳 

#define MotoA_1A 16  //Control MotorA moving Forward（HIGH）/Backward（LOW）

#define MotoA_1B  7  // Control MotorA’s from speed 0~255, or stop (LOW)

#define MotoB_1A 17  // Control MotorB moving Forward（HIGH）/Backward（LOW）

#define MotoB_1B  8  // Control MotorB’s speed from 0~255, or stop (LOW)

// nSLEEP pin connected to Vcc

// nFAULT pin kept floating

------------------------------------------------------------------------------
**程式中透過手機搖桿控制數值，利用bleReciveData回傳各數值(value1,value2)去做邏輯判斷:**

> value1絕對值-1500及value2絕對值-1500皆小於100 (手沒做任何動作) 執行函式BrakeAll() //煞車 <br>
>若未滿足第一點條件且value1大於value2，在value1絕對值大於1500時 (左搖桿右滑) 執行函式turnRight() //右轉 <br>
>若未滿足第一點條件且value1大於value2，在value1絕對值小於1500時 (左搖桿左滑) 執行函式turnLeft() //左轉 <br>
>若未滿足第一點條件且value1小於value2，在value2絕對值於1500時 (左搖桿上滑) 執行函式forward() //前進 <br>
>若未滿足第一點條件且value1小於value2，在value2絕對值小於1500時 (左搖桿下滑) 執行函式backward() //後退 <br>

> BrakeAll()函式     
> `digitalWrite(MotoA_1A, 0);`  <br> `digitalWrite(MotoB_1A, 0);`

> turnRight()函式 <br>
> `digitalWrite(MotoA_1A, 0);` <br>  `nalogWrite(MotoA_1B, 250);` <br>

> turnLeft()函式 <br>
> `digitalWrite(MotoB_1A, 0);` <br>  `nalogWrite(MotoB_1B, 250);` <br>

> forward()函式 <br>
> `digitalWrite(MotoA_1A, 0);` <br> `analogWrite(MotoA_1B, 250);` <br> `digitalWrite(MotoB_1A, 0);` <br> `analogWrite(MotoB_1B, 250);` <br>

> backward()函式 <br>
> `digitalWrite(MotoA_1A, 1);` <br> `analogWrite(MotoA_1B, 5);` <br> `digitalWrite(MotoB_1A, 1);` <br> `analogWrite(MotoB_1B, 5);` <br>
--------------------------------------------------------------------------------------------------------
# 飛時測距防撞
>在本自走車專案中，我們在車體前方安裝了一個VL53L0X紅外線測距器，以實現防撞功能。該元件能夠持續偵測前方與障礙物的距離。如果VL53L0X測距器偵測到物體距離小於30公分，車輛將自動執行後退（backward）程式，直至與障礙物的距離超過30厘米。此後，車輛停止並等待人類下達其他指令。

### **使用example**
[IR_VL53L0X](https://github.com/rkuo2000/Arduino/tree/master/examples/AMB82-MINI/IR_VL53L0X) <br>

> 步驟: <br>
 1.連接VL53L0X與AMB2-mini <br>
 2.上傳到Ameba <br>
 3.若燒錄成功reset後 serial monitor會顯示VL53L0X感測的距離(cm) <br>
----------------------------------------------------------------------
> ### **電路接腳**
![image](https://github.com/wang930510/portable-ChatGPT/assets/136217880/7ba39c79-3fe3-4d46-b3d9-439d1fc3af22)

>在程式的 loop 函數中，使用 int distance = sensor.readRangeContinuousMillimeters(); 這行程式碼來讀取 VL53L0X 的測距值，該值以毫米為單位。<br>
然後，通過 Serial.print(distance / 10); 將距離轉換為公分並打印出來，最後使用 Serial.println(" cm"); 輸出結果並附加單位 " cm"。這段程式碼實現了即時距離測量並提供了易於理解的輸出結果，對於機器人避障、自動導航等應用非常實用。之後可以針對(distance/10)變數進行進一步的應用，例如根據測得的距離來決定機器人的行動路徑，如果距離過近則觸發避障機制，或者根據距離來調整自走車的速度和方向，從而實現更加智能化的控制。<br>

> `int distance = sensor.readRangeContinuousMillimeters();`<br>
> `Serial.print(distance/10);`<br>
> `Serial.println(" cm");`<br>
>`if((distance/10)<30){` <br>
>    `backward();`<br>
>    `delay(50);`<br>
>    `BrakeAll();`<br>
>    `}`<br>
-------------------------------------------------------
# 遙控觸發AI鏡頭辨識

>_**我們使用的VLM的AI模型是AmebaPro2_Whisper_LlavaNext_server。**_<br>

>在本專題中，我們實現了遠端控制與AI辨識功能。該系統能夠在程式碼中預先設定要詢問的問題。例如，在本次專題中，我們選擇執行「what do you see,give answer in a few words.」的指令。後端伺服器接收到鏡頭的資訊後，由AI進行分析並給出回答。

>原本的範例程式碼需要按住按鈕兩秒鐘來觸發AI辨識功能，且連結方式是有線的。我們對此進行了改進，實現了無線啟動功能。<br>

>具體來說，我們將按鈕啟動改為通過V7RC應用程式上的Value3來啟動，從而達到遠端控制的效果。這樣的改進不僅提升了操作的便利性，也使得系統更加靈活和高效。

### **使用example**

[HTTP_Post_TextImage](https://github.com/rkuo2000/Arduino/blob/master/examples/AMB82-MINI/HTTP_Post_TextImage/HTTP_Post_TextImage.ino)
>步驟:<br>
1.在ssid[]加入自己的wifi網路ssid，在pass[]中加入自己網路的密碼<br>
2.在server[]中加入伺服器網址<br>
3.上傳到ameba，等待開發板連接到 Wi-Fi 網路。<br>
4.在V7RC上連接藍牙，利用V7RC-app控制面板滑動右側搖桿(value3)觸發 <br>
5.詢問'what do you see,give answer in a few words.'鏡頭將會拍攝畫面 <br>
6.回答會回傳至serial monitor，伺服器端議會接收到回答的答案及拍攝之圖片 <br>
----------------------------------------------------------------------
>`if ((abs(bleReciveData[value3].ReciveValue) - 1500) > 100) {`<br>
>        `Serial.println("nice");`<br>
>        `buttonPressedFor2Seconds = true};`<br>
>    `else{`<br>
>          `buttonPressedFor2Seconds = false};`<br>


這段程式碼原本是用來檢測按鈕是否被按下長達兩秒，並根據這個檢測結果執行不同的操作。然而，經過修改後，現在改為根據 value3 對應的值來決定是否進行特定操作。<br>
具體來說，這段程式碼會讀取 bleReciveData 陣列中索引為 value3 的 ReciveValue 值，並計算該值的絕對值減去 1500。如果結果大於 100，也就是手機遙控的右邊搖桿有做變化，則程式會輸出 "nice"，這個nice只是方便我們確認是否有執行近來這段，並將 buttonPressedFor2Seconds 變數設置為 true，也就是執行拍照並進行AI辨識的功能；否則，將 buttonPressedFor2Seconds 設置為 false。<br>
**這種改變使得程式的條件判斷不再依賴按鈕的實際按下時間，而是可以遠端無線的方式改變 value3 的值來進行判斷**，從而實現了無線啟動AI辨識的功能，更靈活的觸發條件設定。<br>
