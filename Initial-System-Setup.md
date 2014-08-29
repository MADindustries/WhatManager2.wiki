I run WhatManager2 on Ubuntu. It should run on other Linux distributions, but I haven't tested it and you'll be on your own. What you need to run WM out of the box is:
* A relatively recent Ubuntu distribution.
* Sudo privileges on the machine.
* An Apache webserver. `sudo apt-get install apache2` is sufficient. If you feel adventurous, try nginx and let me know how it goes.
* A MySQL or a compatible database installed. A simple `sudo apt-get install mysql-server` should be OK.
* Python 2.7+. Python 3 is not supported, but may be in the future. The OS probably already came with Python 2.7.x installed.
* You'll need git if you want to clone the repo directly (recommended).