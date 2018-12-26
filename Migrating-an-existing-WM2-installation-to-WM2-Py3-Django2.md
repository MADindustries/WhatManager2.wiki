## Should I use this?

This guide is for people who have previously installed, configured and used WM2 prior to the major upgrade to Python3 and Django2. If your WM installation is still using python 2 or Django <1.9 and you want to update to the latest version in the repo, this guide is for you.

## Important Changes

Here are some things that you should know before upgrading and which may help you decide which method to use:
* WM now installs into a venv managed by pipenv. This means it no longer uses system-level python and dependencies are installed into the venv rather than the system. This matters because many commands you may be used to will now be prefaced with `pipenv run`. Beyond that, they should behave normally
* Apache is no longer required. Part of the installation now downloads and builds a portable version of apache in the venv and uses this as its server. This keeps it isolated from any other servers which may be running on the box. This method was chosen to improve portability and consistency of environment. It is recommended that you do not have the apache package installed on your system.
* The settings.py file has many changes to support Django 2.x. You will be much better off rebuilding this file rather than copying your old one over. (seriously)
* SystemD is now the default service manager and whatmanager is now its own service. This has been tested on ubuntu 16.04 and 18.04. I do not recommend trying to use this version of WM on a linux distro which uses upstart
* The `transmission_new` command has been removed and `transmission_provision` has been extended to accept a `--new` flag with the same behavior
* Celery has been updated to version 4 and the celery start command/script has changed. Please update your cron tab if you have one (only matters if you use the transcoder)

## Clean Installation w/ Torrent Migration (recommended)
This is a clean OS install of Ubuntu 18.04 (or 16.04) with a clean config of WM followed by an automated import of your old WM media folder. This process will not preserve your log, users, or stats. It only carries over the media and torrents themselves.

1. Deploy a clean instance of Ubuntu OS
1. Follow the standard WM install procedure here: [[Home]]
      * Be sure to use a different target media folder for the install. Otherwise, the import will fail as it attempts to migrate old media back to the same place it currently resides. The most basic solution is to rename the old folder and make a new one in its place.
1. Use the `import_wm_media_folder` command:
      * **DISCLAIMER**: This is a destructive process! Although this has been tested, this operates on and potentially modifies the entire media folder, so it is wise to have a backup. No responsibility is taken for lost or damaged media during this import.
      * `pipenv run ./manage.py import_wm_media_folder 'path_to_media_folder'` - this will import all valid media and torrents and will move errored ones into organized folders (based on the error) for easy manual review and import
      * `pipenv run ./manage.py import_wm_media_folder --no-move 'path_to_media_folder'` - this will import all valid media and torrents and will only move the imported ones. Errored media will not be organized and will be left in place
## Unclean Installation w/ Torrent Migration (not recommended, not tested)
This is a clean config of WM on an existing Ubuntu 18.04 or 16.04 installation (which previously hosted an older WM install), followed by an automated import of your old WM media folder. This process will not preserve your log, users, or stats. It only carries over the media and torrents themselves.

1. [Optional but recommended] Make a backup of your database: `mysqldump --user [username] -p [database_name] > filename.sql` e.g. `mysqldump --user root -p what_manager2 > what_manager2.sql` (you will need to use your mysql server user and password)
1. [Optional but recommended] Make a backup of your media folder
1. Clean out the old installation
      1. Remove apache2: `sudo apt remove apache2`
      1. Remove mysql-server: `sudo apt remove mysql-server`
      1. Stop ALL transmission instances: `sudo service transmission-daemon-[instance_name] stop` e.g. `sudo service transmission-daemon-redacted01 stop`
      1. Remove ALL transmission service files: `sudo rm /lib/systemd/system/transmission-daemon-*`
      1. Remove or move transmission config and resume files (only you know where these are). Hint: check your settings.py file for the TRANSMISSION_FILES_ROOT variable. Alternatively, if you will be installing WM into a completely new location, you are safe to just leave these files alone. Mostly, we just want to avoid conflicts when we provision new transmission instances
      1. Follow the remaining steps above in _**Clean Installation w/ Torrent Migration**_ skipping step 1 (of course)

## Unclean Installation w/ Database Migration (strongly advised against)
This is a clean config of WM on an existing Ubuntu 18.04 or 16.04 installation (which previously hosted an older WM install), followed by an attempt to import your existing database. Your media should stay in place and your logs, users, and stats should be preserved. **Be advised that this has a far more significant chance of failure and/or corruption of either your database or media or both. Please do not attempt this without (at minimum) a backup and some solid linux experience. You will also likely need to manually edit the database as some model names have changed (particularly queue > what_queue)**

1. [Strongly Recommended] Make a backup of your database: `mysqldump --user [username] -p [database_name] > filename.sql` e.g. `mysqldump --user root -p what_manager2 > what_manager2.sql` (you will need to use your mysql server user and password)
1. [Optional but recommended] Make a backup of your media folder
1. Backup your settings.py file(s) for reference later (found in WhatManager2, myanonamouse, bibliotik, qobuz2 folders)
1. Stop apache: `sudo service apache2 stop`
1. Install libmysqlclient-dev: `sudo apt install default-libmysqlclient-dev`
1. Upgrade MySQL-Server and database
      1. Verify that you are eligible to upgrade to mysql 8: [https://dev.mysql.com/doc/refman/8.0/en/upgrade-prerequisites.html](MySQL 8.0 Upgrade Prerequisites)
      1. Change mysql major release version to 8.0: `sudo dpkg-reconfigure mysql-apt-config` and choose `mysql-8.0` for the MySQL Server & Cluster version
      1. Upgrade mysql-server: `sudo apt update && sudo apt upgrade` or `sudo apt update && sudo apt install mysql-server` to avoid updating other system packages and only upgrade mysql. (If you are asked what kind of password encryption to use, choose the recommended 'strong' option)
      1. Upgrade the database (you will need to enter you mysql server password to run these): 
            * `mysql -u root -p -e 'SET GLOBAL innodb_fast_shutdown = 1;'`
            * `mysql_upgrade -u root -p`
1. Remove apache2: `sudo apt remove apache2`
      * Note: If you use apache for hosting anything else on this server, you will not want to remove it. Instead, just make sure that none of the hosts are conflicting with port 80 unless you intend to modify the port that WM uses
1. Pull latest WM2 from repository (cd in WhatManager2 folder and do `git pull`)
1. Reset and clean repo (very destructive! this will remove everything in the WhatManger2 repo folder that is not part of the repo. make sure you do not have backups in this folder): `git reset --hard` and `git clean -dfx`
1. Follow steps 4-11 of [[Installing WM Core]]. You can use your old settings files as a reference to fill values in the new settings files. Note that simply replacing the settings files with your old backed up ones will cause issues.
      * If mysqlclient fails to install during venv creation, you likely need to install the correct version of libmysqlclient-dev from the ubuntu repo rather than the mysql repo
1. You should now have a working, updated, migrated WM :)

## Troubleshooting

Since this has not been widely attempted yet, there aren't really any troubleshooting tips. If you have an issue, pm Sudo on RED or join the #wm2 channel on the RED IRC