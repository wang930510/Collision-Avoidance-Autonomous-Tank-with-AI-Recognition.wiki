## 馬達藍芽遙控
> ### **`BLE-V7RC APP`**
APP 提供了兩個 Channel 與四個 Channel 控制的版本，分別可以控制兩個伺服馬達或是四個伺服馬達。
可相容於大部分的遙控車。您可以透過設定校正油門與方向的伺服馬達設定
![image](https://github.com/wang930510/portable-ChatGPT/assets/136217880/4232c339-5cee-47f0-96c5-441aa4103621)
**我們使用的模型是坦克:**
> 範例字串：SRT1000200015001500# 起始字串：SRT 上限：2000 (10進位) 中央：1500 (10進位) 下限：1000 (10進位)

> 圖形排列： 第一組4位數為左側水平控制，第二組4位數為左側垂直控制 第三組4位數為右側垂直控制，第四組4位數為右側水平控制

**使用example: [BLE - V7RC Car With Video Streaming](https://www.amebaiot.com/en/amebapro2-arduino-ble-v7rc/)**
步驟:
1. Setup RTSP Streaming
2. 在ssid[]加入自己的wifi網路ssid，在pass[]中加入自己網路的密碼
3. 上傳到Ameba。 等待開發板連接到 Wi-Fi 網絡。 開發板的 IP 地址和網絡端口號將顯示在Serial Monitor中。![](https://www.amebaiot.com/wp-content/uploads/2023/01/ble/rtsp-v7rc-P04.png) (此圖為範例)
4.  打開V7RC APP，選擇“Control Centre”，NETWORK部分下，選擇“BLE”，單擊DEVICE，然後選擇AMEBA_BLE_DEV，然後單擊“LINK”按鈕連接到Ameba開發板  
![](https://www.amebaiot.com/wp-content/uploads/2023/01/ble/rtsp-v7rc-P11.png) (此圖為範例)
5. 若連接成功serial monitor會顯示成功連接的資訊即可開始遙控
> ### **電路接腳**

## 飛時測距防撞

## 遙控觸發AI鏡頭辨識
