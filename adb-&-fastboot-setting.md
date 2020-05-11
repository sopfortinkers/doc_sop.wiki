## Google adb & fastboot setting

下載Google platform tools:<br>
https://developer.android.com/studio/releases/platform-tools
<br>
<br>

目前版本為platform-tools_r30.0.0-windows.zip，將其解壓縮後加入系統環境變數
<br>

1. Control Panel\System and Security\System 選擇 Advanced system settings
![](https://github.com/sopfortinkers/doc_sop/blob/master/image/03_adb/1_advance_system_setting.png)
<br>
<br>
<br>

2. 在Advanced頁面下點選Environment Variables
![](https://github.com/sopfortinkers/doc_sop/blob/master/image/03_adb/2_system_properties.png)
<br>
<br>
<br>

3. 在底下Path中，點選Edit
![](https://github.com/sopfortinkers/doc_sop/blob/master/image/03_adb/3_path.png)
<br>
<br>
<br>

4. Edit並新增解壓縮資料夾的路徑
![](https://github.com/sopfortinkers/doc_sop/blob/master/image/03_adb/4_new_adb_path.png)
<br>
<br>
<br>

5. PC端開啟cmd並輸入指令adb version確認是否有安裝成功(cmd需要環境變數設定後，重新開啟)
![](https://github.com/sopfortinkers/doc_sop/blob/master/image/03_adb/5_check_adb_status.png)
<br>
<br>
<br>
當adb連接時沒有抓到裝置，請先用以下指令排除<br>
adb kill-server<br>
adb devices<br>
<br>
<br>
<br>

