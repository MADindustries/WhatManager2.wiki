You don't have to start anew when using WM. You can import your existing torrents in WM without a hassle. You you want to add a torrent, you can do it in two steps:

1. Copy the torrents files in the appropriate directory. You have to follow WM naming standards - `<torrent id>/<default torrent name>/files`. If that's unclear, see how WM organizes files currently. Do it in the same way.
1. Add the torrent to your Transmission using any regular remote control UI. I use _Transmission Remote GUI_. Make sure you point it to the right parent directory. That should be `<download location>/<torrent id>`. Transmission will append the default torrent name automatically.

   Instead of manually adding the torrent, you can also try adding the torrent to WM by pasting the permalink in the dashboard or using the userscript integration and clicking [DL]. **If you have multiple download locations**, make sure you have added the files to the preferred one. Otherwise WM will not see the files and download them to the preferred location. You don't want that.
1. Wait for the next sync period (by default 2 minutes) and you should see the torrent appear and that event reflected in the log.