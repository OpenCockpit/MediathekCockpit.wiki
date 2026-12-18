# Web Interface

MediathekCockpit adds a page to **OpenWebif**, so you can search the Mediatheken and queue downloads from a browser on
your PC, tablet or phone. The search and the downloads are done **on the box**, by the same code as the screens of the
plugin: the browser only shows the list and tells the box which programmes you ticked.

OpenWebif must be installed on the box (it is on most images). The page uses its login; MediathekCockpit has no login of its own.

## Opening the page

In OpenWebif choose **Extras** and then **MediathekCockpit**. It opens in a new window. You can also open the address
directly:

```
http://<box>/mediathek
```

The entry appears after the **first restart of Enigma2** following the installation of the plugin (OpenWebif reads the
pages of other plugins only when it starts).

## Using it

1. Type a search text and press **Enter** or **Search**. The text is matched against topic and title, as in the plugin.
2. The list shows the topic, title, channel, broadcast date and time, the qualities on offer, the size and the duration. Click an entry to
   tick it (a second click removes the tick). **Double-click** shows or hides the description. The box at the top of the list ticks all
   entries that are shown.
3. **More results** adds the next page of the search (the page size is the *Entries in list* setting of the plugin).
4. Press **Download (n)**. The box adds one download job for each ticked programme and the line at the bottom says how many were
   added, and why any were not.

Under the list, **Downloads** shows the running downloads with their progress. It is refreshed every 5 seconds. The same downloads are
in the *Download Manager* of the plugin and in JobCockpit, where you can cancel them.

## What is taken from the settings

The page uses the settings of the plugin (see [Settings](Settings)): the number of results per page, *Show future movies*
programmes*, the three skip filters, *Skip short duration*, *Movie resolution* and the **download directory**. Files are named and saved as described in
[Downloads](Downloads).

## When a download is not added

The bottom line names each programme that was not added, with the reason:

| Reason | Meaning |
|---|---|
| No valid stream detected. Maybe it is not available in your country. | The entry has no usable address, or the broadcaster delivers an empty playlist. Programmes of **ORF** and some others are **geo-blocked**: a box outside Austria gets an empty playlist |
| Please check movie directory in plugin settings. | The download directory does not exist or is not mounted |
| Already in the downloads | The same file is already queued or running |
| Search again | The box no longer knows the entry (it keeps the last 2000 programmes that were shown, and forgets them when Enigma2 restarts). Search again |
| Download failed | Anything else; see the debug log (lines starting with `MTC:`) |

## Limitations

- Searching and adding a programme with a playlist (HLS) takes a few seconds per programme, because the playlist is read first.
- There is no playback in the browser. To watch, use the plugin on the box.
- If another plugin has already added pages to OpenWebif's own list, make sure that MediathekCockpit's entry still appears; OpenWebif
  skips the files in its `WebChilds/External` folder as soon as a plugin has registered a page. That folder is empty on a standard image.
