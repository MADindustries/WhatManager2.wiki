**Only one thing doesn't work properly with Nginx right now: creating and loading the userscripts.**

Hosting WM using Nginx is a bit more convoluted than using Apache. The required steps are:

1. Download uwsgi using `pip install uwsgi`.
1. Create an .ini file and fill it with something like the following or read this [external guide](http://uwsgi-docs.readthedocs.org/en/latest/tutorials/Django_and_nginx.html):

    ```
[uwsgi]
socket = 127.0.0.1:3031
chdir = /home/<PATH>/WhatManager2/
wsgi-file = WhatManager2/wsgi.py
processes = 4
threads = 2
master = true
    ```
1. Edit your domain's configuration file, for example `/etc/nginx/sites-enabled/default.conf`, and add these rules:

    ```
    location ^~ /static/admin {
        alias /usr/local/lib/python2.7/dist-packages/django/contrib/admin/static/admin;
        auth_basic off;
        allow all;
    }

    location ^~ /static {
        alias /home/<PATH>/WhatManager2/static;
        satisfy any;
        autoindex off;
        allow all;
    }

    location / {
        include uwsgi_params;
        uwsgi_pass 127.0.0.1:3031;
        auth_basic off;
        allow all;
    }
    ```
1. If you want to host it in a subfolder instead of the domain root, follow this guide: [[Hosting WM in a subfolder]]. Next, add these two lines underneath location/subfolder (only subfolder has to be replaced with your subfolder's name):
    ```
        uwsgi_param SCRIPT_NAME /subfolder;
        uwsgi_modifier1 30;
    ```
1. Reload the Nginx config using `sudo /etc/init.d/nginx reload`.
1. Start a tmux or screen session and start WM using `uwsgi <inifile>.ini`. Optionally, add a `&` at the end of the command to run it in the background while still outputting to stdout and stderr.
