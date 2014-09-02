**This is experimental and a few things do not work as intended**

Hosting WM using Nginx is a bit more convoluted than using Apache. The required steps are:

1. Download uwsgi using `pip install uwsgi`.
1. Create an .ini file and fill it with:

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
1. Reload the Nginx config using `sudo /etc/init.d/nginx reload`.
1. Start a tmux or screen session and start WM using `uwsgi --master <inifile>.ini`. Optionally, add a `&` at the end of the command to run it in the background while still outputting to stdout and stderr.

This will run WM in you domain's root. So far, I could not get it to work in a subfolder using [these instructions](https://github.com/karamanolev/WhatManager2/wiki/Hosting-WM-in-a-subfolder).
