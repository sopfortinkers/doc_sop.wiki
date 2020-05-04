#### RJ45 USB網卡安裝與設定



1. 開啟裝置管理員，確認是哪一個裝置，此為Realtek USB GbE Family Controller

![device manager](https://github.com/sopfortinkers/doc_sop/blob/master/image/01_pc_usb_network_adapter/1_device_manager.png)
<br>
<br>
<br>


2. 到網路介面卡選取對應裝置，按下滑鼠右鍵並選擇內容

![network adapter](https://github.com/sopfortinkers/doc_sop/blob/master/image/01_pc_usb_network_adapter/2_network_adapter.png)
<br>
<br>
<br>



3. 選取TCP/IPv4的properties

![property](https://github.com/sopfortinkers/doc_sop/blob/master/image/01_pc_usb_network_adapter/3_ethernet_properties.png)
<br>
<br>
<br>



4. 將此USB網卡的IP設定為192.168.100.101

![ip](https://github.com/sopfortinkers/doc_sop/blob/master/image/01_pc_usb_network_adapter/4_ip_setting.png)
<br>
<br>
<br>



5. PC端開啟cmd確認是否有設定此USB網卡成功，可透過ipconfig查看是否有192.168.100.101

![ipconfig](https://github.com/sopfortinkers/doc_sop/blob/master/image/01_pc_usb_network_adapter/5_ipconfig.png)
<br>
<br>
<br>



6. PC端設定好之後，可以透過此USB網卡與device溝通，PC端使用cmd ping指令來檢查設置

![ping device](https://github.com/sopfortinkers/doc_sop/blob/master/image/01_pc_usb_network_adapter/6_ping_device.png)
<br>
<br>
<br>



PS: 若USB網卡driver沒有被自動安裝，請自行找對應廠商提供driver
<br>
<br>
<br>

