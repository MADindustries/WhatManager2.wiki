### These instructions are out of date and need to be updated to support WM python3 / django2


Hosting WM in a subfolder isn't very hard. There are a few configuration options you have to get right, everything is the same:

1. In your apache settings, fix the `WSGIScriptAlias` and `Alias`es to start with your desired folder, so `/wm` instead of `/`, the same goes for `/static` and `/static/admin`.
1. In settings.py
   1. If using userscripts, fix your USERSCRIPT_WM_ROOT to be like `http://domain.com/wm`. Reinstall the userscripts.
   1. Fix your `STATIC_URL` to include your subfolder.
   1. Fix your `LOGIN_URL` to include your subfolder.
1. Fix your cronjobs to include the subfolder in the curl URL.