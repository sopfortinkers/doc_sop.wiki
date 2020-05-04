### Error code table

update date: 20200504
<br>
<br>

| error code | name | description |
| :--: | :--- | :--- |
| 0001 | UNKNOWN_RESULT | undefined fail case |
| 1000 | EEPROM_SN_INCORRECT_LEN | incorrect sn length |
| 1001 | EEPROM_SN_NOT_EQUAL | input sn is not equal with eeprom sn |
| 1005 | EEPROM_MAC_INCORRECT_LEN | incorrect mac length |
| 1006 | EEPROM_MAC_ETH0_NOT_EQUAL | eeprom mac is not equal with eht0 mac |
| 1007 | EEPROM_MAC_NOT_EQUAL_INPUT | eeprom mac is not equal with input mac |
| 1010 | MAC1_MAX8MQ_FAIL | detect nxp max8mq fail |
| 1011 | MAC1_DEVICE_FAIL | detect device boot fail |
| 1012 | MAC1_INCONSISTENT_FAIL | lan1 mac and eth0 are inconsistent |
| 1013 | MAC1_LED_FAIL | lan1 led fail |
| 1014 | MAC1_SPEED_FAIL | lan1 speed fail |
| 1020 | MAC2_FAIL | write lan2 mac fail |
| 1021 | MAC2_DEVICE_FAIL | detect device boot fail |
| 1022 | MAC2_INCONSISTENT_FAIL | lan2 mac and eth1 are inconsistent |
| 1023 | MAC2_SPEED_FAIL | lan2 speed fail |
| 1024 | MAC2_LED_FAIL | lan2 led fail |
| 1025 | MAC1_MAC2_ABS_FAIL | mac1 and mac2 do not match input rule |
| 1100 | IO_HEADSET | detect headset fail |
| 1115 | IO_CAMERA_1 | detect camera ov5647 fail |
| 1116 | IO_CAMERA_2 | detect camera imx219 fail |
| 1120 | IO_USB | detect usb fail |
| 1125 | IO_HDMI | detect hdmi fail |
| 1130 | IO_PANEL | detect panel fail |
| 1135 | IO_WIFI | detect wifi/bt module fail |
| 1140 | IO_DEVICE | detect device fail |
| 1145 | IO_TPU | detect tpu fail |
| 1150 | IO_PTB | detect ptb config fail |
| 1200 | ETHERNET_LIGHT_FAIL | incorrect light display on ethernet |
| 1201 | ETHERNET_PING_FAIL | device ping host fail |
| 1250 | USB_SPEED_FAIL | usb speed fail |
| 1251 | USB_IO_FAIL | detect usb fail |
| 1300 | LCD_FAIL | op check lcd fail |
| 1350 | LED_FAIL | op choose led fail |
| 1400 | AUDIO_IO_FAIL | detect audio device fail |
| 1401 | AUDIO_H_LR_FAIL | op choose audio left and right sound fail |
| 1402 | AUDIO_REC_FAIL | op check audio record fail |
| 1450 | CAMERA_PICTURE_FAIL | detect camera picture fail |
| 1451 | CAMERA_OP_FAIL | op check cmaera fail |
| 1500 | FAN_OP_FAIL | op check fan fail |
| 1550 | DDR_S_FAIL | incorrect ddr size |
| 1600 | PCBID_FAIL | incorrect pcbid sku |
| 1650 | SIM_IMSI_FAIL | check sim imsi fail |
| 1651 | SIM_IMEI_FAIL | check sim imei fail |
| 1652 | SIM_FAIL | check sim fail |
| 1700 | EMMC_HEALTH_FAIL | check emmc health fail |
| 1701 | EMMC_EOL_FAIL | check emmc pre_eol_info fail |
| 1702 | EMMC_SIZE_FAIL | check emmc size fail |
| 1750 | WIFI_RSSI_FAIL | wifi rssi fail |
| 1751 | WIFI_RSSI_E | wifi rssi string exception |
| 1752 | WIFI_RSSI_NONE | wifi connect fail |
| 1800 | BT_DOWN | bt enable fail |
| 1801 | BT_SCAN_FAIL | bt scan dongle fail |
| 1850 | OTG_T_FAIL | otg top side fail |
| 1851 | OTG_B_FAIL | otg back side fail |
| 1852 | OTG_OFF_FAIL | adb check fail |
| 1900 | HDMI_FAIL | op check hdmi fail |
| 1901 | HDMI_IO_FAIL | detect hdmi fail |
| 1950 | GPIO_FAIL | 40 pin gpio test fail |
| 2000 | VOLTAGE_3V_NONE | get 3v voltage fail |
| 2001 | VOLTAGE_3V_FAIL | incorrect 3v voltage |
| 2002 | VOLTAGE_5V_NONE | get 5v voltage fail |
| 2003 | VOLTAGE_5V_FAIL | incorrect 5v voltage |
| 2050 | RTC_FAIL | rtc fail |
| 2051 | RTC_CONNECT_FAIL | detect device fail |
| 2052 | RTC_BOOT_TIME_FAIL | check boot time more than 1~2 minute |
| 2100 | PIN_START | detect device fail |
| 2101 | PIN_SUSPEND_FAIL | suspend test fail |
| 2102 | PIN_RESUME_FAIL | detect device fail after resume |
| 2103 | PIN_RESUME_EXCEPTION | incorrect status after resume |
| 2104 | PIN_REBOOT_FAIL | detect device when reboot stage |
| 2105 | PIN_RESET_FAIL | boot time more than 2 min after reset |
| 2106 | PIN_LED_FAIL | detect power pin led fail |
| 2107 | PIN_CLICK_FAIL | detect power click fail |
| 2150 | UBOOT_FAIL | fastboot check uboot status fail |
| 2152 | FLASH_IMAGE_FAIL | check flash image fail |
| 2154 | FASTBOOT_FAIL | check fastboot device fail |
| 2220 | Thermal_FAIL | get thermal fail |
| 5000 | NPU_IO | detect npu device fail |
| 5001 | NPU_DDR_F_FAIL | incorrect npu ddr frequency |
| 5002 | NPU_DDR_S_FAIL | incorrect npu ddr size |
| 5005 | TPM_FAIL | detect tpm fail |
| 5006 | SECURE_M_FAIL | detect secure module fail |
| 5007 | MSATA_FAIL | detect mSata fail |
| 5008 | CAN_BUS_FAIL | can bus test fail |
| 5009 | RS232_FAIL | rs232 test fail |
| 5010 | RS422_FAIL | rs422 test fail |
| 5011 | RS485_FAIL | rs485 test fail |
| 5012 | PCIE_LAN_FAIL | pcie_lan test fail |
| 5013 | DIO_FAIL | dio test fail |
| 5014 | TS_AUDIO_OTP_FAIL | tinker_s otp size less than spec |
| 5015 | TS_AUDIO_FW_VER_FAIL | tinker_s update fw fail |
| 5016 | TS_AUDIO_OTP_UPDATE_FAIL | tinker_s fw version incorrect |
| 5017 | OTP_SIZE_FAIL | tinker_s fw incorrect, otp size less than lower limit |
| 5018 | RELAY_BOARD_COM_FAIL | get relay board com port fail |
| 9000 | SN_LEN_FAIL | incorrect sn length |
| 9001 | ADB_SSH_FAIL | connect device fail |
| 9002 | LOG_COPY_FAIL | copy test log file fail |
| 9003 | EMMC_FAIL | dd emmc test fail |
| 9004 | RUNNING_FAIL | check result log is not pass |
| 9005 | AGING_FAIL | check result log is not pass |
| 9006 | TEMPERATURE_FAIL | test temperature out of spec. 75 degree |
| 9007 | POWER_ON_OFF_TIMES_FAIL | the times of power on off less than criteria |
| 9008 | POWER_ON_OFF_DEGREE_FAIL | test temperature out of spec. 75 degree |


