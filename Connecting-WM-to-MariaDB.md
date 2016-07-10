MariaDB is a fork of MySQL led by the latter's original developers. It is designed to be a drop-in replacement and thus can be used, as one would expect, with little adjustment to the configuration of WhatManager.

### Installation
I install MariaDB 10.1 by following the [repository configuration tool](https://downloads.mariadb.org/mariadb/repositories).

### Setup
In `setup.sh`, replace the package libmysqlclient-dev with libmariadbclient-dev. All other steps should be followed as in the main setup guide.