You don't have to start anew when using WM. You can import your existing torrents in WM without a hassle. You you want to add a torrent, you can do it in two steps:

1. Copy the torrents files in the appropriate directory. You have to follow WM naming standards - `<torrent id>/<default torrent name>/files`.
1. Add the torrent to your Transmission using any regular remote control UI. I use _Transmission Remote GUI_. Make sure you point it to the right parent directory. That should be `<download location>/<torrent id>`. Transmission will append the default torrent name automatically.
1. Wait for the next sync period (by default 2 minutes) and you should see the torrent appear and that event reflected in the log.