# Overview

## `NFOHandler` classes:
* hold video details, and soup
* perform actual load + save
  * `load()` includes parsing / building the XML content
* derived classes:
  * `NFOUpdateHandler`: just load NFO
  * `NFOUpdateHandler`: load NFO and export playcount, ...
  * `NFORebuildHandler` (virtual)
  * `NFOMovieRebuildHandler`

## `Library` module:
* to be used as: `import resources.lib.library as Library`
* move `JSONRPC_METHODS`, `get_details()` and `get_list()` from `BaseTask`

## `BaseTask`:
* `__init__(task_family, video_type, ignore_script)`
* common skeleton for processing a single entry, or a list
  * load script
  * loop through entries, and for each:
    * optionally apply script (see `self.ignore_script`)
    * call overloaded `process_entry()`
  * call post process method 
* provide:
  * `load_script()`
  * `apply_script()`
* overloaded methods:
  * `get_entries()`
  * `process_entry()`

# Questions:
* where should we manage falling back to a different handler?