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

# Alternative method using Gunicorn (and systemd)
Gunicorn is an alternative to uwsgi. There's nothing wrong with uwsgi but I was having some issues setting it up at one point and decided to try an alternative, which I ended up sticking with. I run this setup on Ubuntu 16.04, where systemd is the default init system (which has been the case since 15.04). My setup is quite similar to what's recommended in their [documentation](http://docs.gunicorn.org/en/stable/deploy.html).

## nginx
1. Install nginx. The version in the xenial repository is currently quite recent, and that can be installed with: `sudo apt install nginx`
2. Disable the default site: `sudo rm /etc/nginx/sites-enabled/default`
3. Create a new file at e.g. /etc/nginx/sites-available/whatmanager2 with the following contents:
    ```
    upstream app_server {
        # fail_timeout=0 means we always retry an upstream even if it failed
        # to return a good HTTP response
        server unix:/run/gunicorn/socket fail_timeout=0;
    }
    server {
        listen 80 default_server;
        listen [::]:80 default_server;
        client_max_body_size 4G;

        server_name myhostname;

        keepalive_timeout 5;

        location / {
                include proxy_params;
                proxy_redirect off;
                proxy_pass http://app_server;
        }
        location ^~ /static/admin {
                alias /usr/local/lib/python2.7/dist-packages/django/contrib/admin/static/admin;
        }
        location ^~ /static {
                alias /path/to/WhatManager2/static;
                satisfy any;
                autoindex off;
        }
    }
    ```
4. Enable the new site with e.g. `sudo ln -s /etc/nginx/sites-available/whatmanager2 /etc/nginx/sites-enabled/whatmanager2`
5. Reload the nginx configuration with `sudo systemctl reload nginx`

## Gunicorn
1. Download Gunicorn using (sudo if necessary) `pip install gunicorn`
2. Create a gunicorn service file, for example /lib/systemd/system/gunicorn.service with the following contents:
    ```
    [Unit]
    Description=gunicorn daemon
    Requires=gunicorn.socket
    After=network.target

    [Service]
    PIDFile=/run/gunicorn/pid
    User=<user to run WM as>
    Group=<group to run WM as e.g. www-data>
    WorkingDirectory=/path/to/WhatManager2
    ExecStart=/usr/local/bin/gunicorn --pid /run/gunicorn/pid WhatManager2.wsgi:application
    ExecReload=/bin/kill -s HUP $MAINPID
    ExecStop=/bin/kill -s TERM $MAINPID
    PrivateTmp=true

    [Install]
    WantedBy=multi-user.target
    ```
3. Create a gunicorn socket file e.g. /lib/systemd/system/gunicorn.socket with the following contents:
    ```
    [Unit]
    Description=gunicorn socket

    [Socket]
    ListenStream=/run/gunicorn/socket

    [Install]
    WantedBy=sockets.target
    ```
4. Create e.g. /usr/lib/tmpfiles.d/gunicorn.conf with the following contents:
    ```
    d /run/gunicorn 0755 someuser somegroup -
    ```
5. Enable the gunicorn socket so it starts at boot:
    ```
    sudo systemctl enable gunicorn.socket
    ```
6. Start the gunicorn socket:
    ```
    sudo systemctl start gunicorn.socket
    ```

You should now be able to access the site from your browser; Gunicorn will start automatically.