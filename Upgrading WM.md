Upgrading WM should be a simple procedure:

1. git pull
2. ./manage.py migrate
3. ./restart_wsgi.py

If you have issues, try `sudo service apache2 restart`. If that doesn't work, PM `karamanolev` on What.