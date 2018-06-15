# What is it about?
With large libraries and / or multi-room configurations, NFO files are certainly the best solution to manage video information, especially when dealing with mixed media center solutions (Kodi, Plex, Emby, ...).
The nfo sync addon for Kodi (_service.nfo.sync_) is designed to help Kodi maintaining both the Kodi library and the NFOs files updated at any time.

# What are NFO files?
* basically just text file, containing information about a video file: title, poster, actors, ...
* content is formatted in XML
* they live together with their associated video file:
  * at the same location as the video file,
  * with the same name as the video file (with extension .nfo however),
  * when a video file is moved to a different folder, the .nfo file must be moved with it.

# What are the advantages for advanced users?
* NFO files constitute a standardized, centralized, solution-agnostic source of metadata:
  * XML is ssoooo standard
    * Kodi / Plex / Emby will integrate NFO files natively, no addon to install, no configuration needed. Pure standard.
  * if I can access my video files, then I can access their associated metadata. No b***shit, IT IS as simple as it seems.
    * no database-related stuff, no backup I will probably forget to setup, no password I will never remember. Keep It Simple.
* That is also the most sustainable source of data:
  * No scraping needed:
    * scraping is not something I should run every time I setup a new device
    * no scraping => no scraping misconfiguration, no gaps linked to scraper implementations
    * I will get the same information at any time, on any device, and on any media center solution: same title, same poster, ...
  * XML is an extensible language:
    * Kodi / Plex / Emby may each extend the content, by adding more metadata, without breaking compatibility with others
  * If the video file is here, the associated metadata is, too. So I will get the same result, even if I:
    * move the files from one folder to another,
    * copy from one NAS to another,
    * install a new awesome media center solution, uninstall this crap, install another one my friend told me about, install a beta version on Docker that should work this time, ... anything I want. No boring SQL query, to correct some paths in a DB, nothing. Just pure file operations.

# OK, it seems so great... so why only few people use NFOs?
Good question indeed :-)

First, NFOs are probably overkill for most of the people, who run only a single Kodi instance and have a few dozen video files that will change regularly. Maintaining a NFO source of data often requires third party tools (see [Kodi wiki / Supplemental Tools](https://kodi.wiki/view/Supplemental_tools)) to perform mass updates on NFOs files.

Second, there are severe drawbacks when dealing with NFO files on Kodi:
* NFOs are intended for the **initial import** of videos only
* all subsequent updates on the files will not be taken into account by Kodi, unless you:
  * manually refresh each and every entry that need some,
  * purge your library, and perform a full import again
* Kodi will not update the NFO files:
  * so it will not save useful information in NFOs: watched state, user rating, resume point

# Here comes nfo sync!
The nfo sync addon aims at addressing these limitations of Kodi, when using NFO files as your video information.
Basically, it automates some simple behavior to ensure a two-way synchronization:
* **Import**: refresh Kodi entries whose associated NFOs have been updated
  * NFO -> Kodi
  * triggered on: video library scan (_Kodi event: VideoLibrary.OnScanFinished_)
* **Export**: inject the updated value of 'watched', 'user rating' and 'resume point' into the NFO file
  * Kodi -> NFO
  * triggered on: watched status toggle (_Kodi event: VideoLibrary.OnUpdate / payload = 'playcount')