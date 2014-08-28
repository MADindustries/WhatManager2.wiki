This page will help you get started with WM core. What it will do after you complete these steps is:
* Display information about free disk space, torrents, etc.
* Synchronize its database with the torrent client instances. It will display torrent download progress, torrents with tracker or other errors and recently downloaded torrents.
* Add torrents to best torrent client instance from the homepage. You can paste What permalinks and click `Add`.
* Monitor your user profile on What and display graphs based on that.
* Keep a log of the events that happen on the torrents.

1. Clone the GitHub repo in a directory of your choice. I use `/mnt/tank/lamp/django/WhatManager2` 22. `cd` inside.
1. If you have transmission installed, skip this this step. Run `./setup_transmission-2.84.sh`. This will download and install a recent version of libevent needed by Transmission and Transmission 2.84.
1. Run `./setup.sh`. This will make sure the required system packages are installed, the required python packages are installed and the media directory has the correct rights.
1. You have to create the SQL database. You can name it whatever you want, I use `what_manager2`. Make sure the collation is utf8_unicode_ci. A command that does that is `mysql -u root -p -e 'CREATE DATABASE what_manager2 COLLATE utf8_unicode_ci;'`
1. Create the required tables and initialize the admin user account by running `./manage.py syncdb`.