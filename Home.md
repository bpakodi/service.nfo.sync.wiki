# service.nfo.sync Kodi addon

## Why?
With large libraries and / or multi-room configurations, NFO files are certainly the best solution to manage video information, especially when dealing with mixed media center solutions (Kodi, Plex, Emby, ...).

### What are NFO files?
* basically just text file, containing information about a video file: title, poster, actors, ...
* content is formatted in XML
* they live together with their associated video file:
  * at the same location as the video file,
  * with the same name as the video file (with extension .nfo however)
  * when a video file is moved to a different folder, the .nfo file must be moved with it

### What are the advantages for advanced users?
* NFO files constitute a standardized, centralized, solution-agnostic source of metadata:
  * XML is ssoooo standard
    * Kodi / Plex / Emby will integrate NFO files natively, no addon to install, no configuration needed. Pure standard.
  * if I can access your video files (and I should), then I can access the associated metadata. No b**shit, IT IS as simple as it seems.
    * no database-related stuff, no backup I will probably forget to setup, no password I will never remember. Keep It Simple.
* That is also the most sustainable source of data:
  * No scraping needed:
    * same information on any device, on any media center solution: same title, same poster, ...
    * no scraping misconfiguration, I can install / remove any device and still get the same result
  * XML is an extensible language:
    * Kodi / Plex / Emby may each extend the content, by adding more metadata, without breaking compatibility with others
* If the video file is here, the associated metadata is, too. So I will get the same result, even if I:
  * move the files from one folder to another,
  * copy from one NAS to another,
  * install a new awesome media center solution, uninstall this crap, install another one my friend told me about, install a beta version on Docker that should work this time, ... anything I want. No boring SQL query to correct some paths in a DB, nothing. Just pure file operations.

### OK, it seems so great. So why aren't people use it?
Good question indeed :-)

