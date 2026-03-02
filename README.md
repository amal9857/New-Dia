# New-Dia

Official website for Dia

## Deploy to PythonAnywhere

1. Create account at pythonanywhere.com
2. Open Bash console
3. Clone repository:
   ```
   git clone https://github.com/amal9857/New-Dia.git
   cd New-Dia
   ```
4. Install dependencies:
   ```
   pip3 install --user -r requirements.txt
   ```
5. Go to Web tab → Add new web app → Manual configuration → Python 3.10
6. Set source code: `/home/yourusername/New-Dia`
7. Edit WSGI file, replace all content with:
   ```python
   import sys
   path = '/home/yourusername/New-Dia'
   if path not in sys.path:
       sys.path.append(path)
   
   from wsgi import app as application
   ```
8. Reload web app
9. Visit: yourusername.pythonanywhere.com
