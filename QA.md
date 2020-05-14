### Q & A:

Case 1: 如何修改廠內站名 <br>
站名修改因素: <br>
因應SFIS針對不同的project需要對應不同的mapping rule所提供的命名規則，按照EMS廠提出的mapping rule去對照test flow內的順序來命名<br>
<br>
程式端站名不變，只修改SFIS對應的站名稱，以解耦的方式去運行<br>
TE需要修改如下檔案<br>
主測試目錄下有個 ComSfisTool.dll.config，需修改 <add key="目前站名" value="對應站名" <br>

EX:<br>
<add key="目前站名" value="對應站名"/> <br>
目前站名="BMMI-1"<br>
目前站名="PF21"<br>
對應站名須由 test station flow sop內提供<br>
<br>
