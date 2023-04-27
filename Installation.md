## Local installation (Windows 10, Python 3.10, PowerShell)

```
git clone https://github.com/seruva19/kubin
cd kubin
py -3.10 -m venv venv
./venv/Scripts/Activate.ps1
pip install -r requirements.txt
py src/kubin.py
```
GUI then should be available at http://127.0.0.1:7860/
<br>
To update to latest version, use:
```
git pull
pip install -r requirements.txt
```