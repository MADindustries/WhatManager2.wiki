By default Transmission won't auto start with the system. If you want to make it auto start, run
``sudo update-rc.d transmission-daemon-passtheheadphones01 defaults``
If you ran transmission_new only once, you have to run this command only once. Your subsequent instances are named `transmission-daemon-passtheheadphones02`, etc. Run this for each and Transmission will autostart.