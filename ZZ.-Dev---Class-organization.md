# Overview

## `NFOHandler` classes:
* similar to `ExportStrategy`
  * hold video details, and soup
* perform actual load + save
  * `load()` includes parsing / building the XML content
* derived classes:
  * `NFOUpdateHandler`: just load NFO
  * `NFOUpdateHandler`: load NFO and modify wtached,
  * `NFORebuildHandler` (virtual)
  * `NFOMovieRebuildHandler`

## `Library` module:
* to be used as: `import resources.lib.library as Library`
* move `get_details()` and `get_list()` from `BaseTask`

## `BaseTask`:
* `__init__()`
* common skeleton for processing a single entry, or a list
  * load script
  * loop through entries, and for each:
    * optionally apply script (see `self.ignore_script`)
    * call overloaded `process_entry()`
  * call post process method 
* overloaded methods:
  * `get_entries()`
  * `process_entry()`
* provides:
  * `load_script()`
  * `apply_script()`

# Questions:
* where should we manage falling back to a different handler?