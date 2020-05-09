## Python install

PC端測試環境:<br>
OS: Windows 10 64bit
python: python 3.6 64bit
<br>
<br>

Python下載:<br>
https://www.python.org/downloads/release/python-360/
<br>
[Windows x86-64 executable installer](https://www.python.org/ftp/python/3.6.0/python-3.6.0-amd64.exe)
<br>
<br>
<br>

安裝前請點選"Add Python 3.6 to PATH"，接著點下Install NOW自動安裝
![python install ui](https://github.com/sopfortinkers/doc_sop/blob/master/image/02_python_install/1_python_install_ui.png)
<br>
<br>
<br>

安裝完成後，PC端開啟cmd輸入指令 "python --version" 確認是否安裝成功
![python version check](https://github.com/sopfortinkers/doc_sop/blob/master/image/02_python_install/2_python_check_version.png)
<br>
<br>
<br>

Python套件安裝，PC需要安裝對應套件後才能夠測試。PC請確認有對外網路<br>
PC端開啟cmd並輸入以下指令來安裝套件<br>
python -m pip install --upgrade pip
pip install -r python_requirements.txt
<br>
<br>
<br>


CSC only:<br>
[wkhtmltox-0.12.5-1.msvc2015-win64.exe](https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox-0.12.5-1.msvc2015-win64.exe)<br>
<br>
點兩下自動安裝，並將wkhtmltopdf目錄下的bin路徑加入到環境變數中<br>
此套件為python create pdf package，提供CSC產生測試report
<br>
<br>
<br>

若要透過網路安裝，可將套件寫入 requirment.txt，以下面指令安裝<br>
pip install -r requirement.txt<br>
<br>


