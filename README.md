# New-Dia

Official website for Dia

## Deploy to PythonAnywhere

1. Open Bash console on pythonanywhere.com
2. Clone repository:
   ```
   git clone https://github.com/amal9857/New-Dia.git
   cd New-Dia
   ```
3. Install dependencies:
   ```
   pip3 install --user -r requirements.txt
   ```
4. Go to Web tab → Add a new web app → Manual configuration → Python 3.10
5. Set source code: `/home/Diaaa/New-Dia`
6. Edit WSGI file, replace all content with:
   ```python
   import sys
   path = '/home/Diaaa/New-Dia'
   if path not in sys.path:
       sys.path.append(path)
   
   from wsgi import app as application
   ```
7. Reload web app
8. Visit: Diaaa.pythonanywhere.com
