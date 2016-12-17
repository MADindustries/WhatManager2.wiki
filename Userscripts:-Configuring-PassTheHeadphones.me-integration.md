You can have WM integrated straight in your PassTheHeadphones interface. How cool is that? And setup is extremely simple as well! If you have userscripts, you should know that you need the Greasemonkey plugin if you are on Firefox and Tampermonkey if you are on Chrome.

1. Open your `settings.py`, find the line `USERSCRIPT_WM_ROOT`. Set this to the URL where you access your WM. If you use http://mydomain.com to open your WM, put that. **Don't put a trailing slash.**
1. Apply changes by running `sudo service apache2 restart`.
1. Open your WM, go to Userscripts in the menu and click on `PassTheHeadphones.me Integration`. Install it.
1. Go to PTH and enjoy :+1: 