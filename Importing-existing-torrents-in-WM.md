### Importing torrents from external sources

You don't have to start anew when using WM. You can import your existing torrents in WM without a hassle. There is a script that does that. You can use it like that:
```
pipenv run ./manage.py import_external_what_torrent --base-dir "<<torrent data directory>>" "<<.torrent file>>"
```
WARNING: This will move your data from the old place to the new place. It runs sanity checks before actually moving data to WM's directory, so if you mess up the parameters, it will tell you and not explode the universe.

What it does is:

1. Copy the torrent's data files in the appropriate directory. Like `<download dir>/<torrent id>/<default torrent name>/...`.
1. Add the torrents to WM. This will also write out the ReleaseInfo2.txt and .torrent file in the directory, for your reference (as with all other torrents).

### Importing torrents from a previous WM install
```
pipenv run ./manage.py import_wm_media_folder "<<old wm media folder with torrent ID folders inside>>"
```
WARNING: This will move your data from the old place to the new place. It runs sanity checks along the way and will move each folder which fails a check into an appropriate error folder such as "bad_hash", "no_torrents", "multiple_torrents", etc. This makes it easy to manually import/fix those folders and data. Files remaining from imports are moved to an "imported" folder. If you do not want any errored folders to be moved, use the `--no-move` flag. (successful imports will still be moved to the new location)