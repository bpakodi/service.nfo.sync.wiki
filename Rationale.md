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

First, NFOs are probably overkill for most of the people, who run only a single Kodi instance and have a few dozen of video files changing frequently. Maintaining a NFO source of data often requires third party tools (see [Kodi wiki / Supplemental Tools](https://kodi.wiki/view/Supplemental_tools)) to perform mass updates on NFOs files.

Second, there are severe drawbacks when dealing with NFO files on Kodi:
* NFOs are intended for the **initial import** of videos only
* all subsequent updates on the NFO files will not be taken into account by Kodi, unless you:
  * manually refresh each and every video that need it,
  * purge your whole library, and perform a full import again
* Kodi will also not update the NFO files:
  * so it will not save in NFOs some useful information we would like to share amongst our media devices: watched state, user rating, resume point

# So here comes the addon!
The _nfo sync_ addon aims at addressing these limitations in Kodi, when using NFO files as your video information.

Basically, it automates some simple behavior to ensure two-way synchronization:
* **Import**: refresh Kodi entries whose associated NFOs have been updated
  * NFO -> Kodi
  * triggered when: video library scan is finished
* **Export**: inject the updated value of 'watched', 'user rating' and 'resume point' into the NFO file
  * Kodi -> NFO
  * triggered when: watched status is toggled on a video (more triggers soon?)

Many aspects of the service internal processing may be adjusted in the [addon settings](../Installation-&-Configuration), although the default configuration should be fine for most of users.
