# Overview

## `NFOHandler` classes:
* holds video details, and soup
* performs actual query to library, and load + save to file
* provides:
  * `load()` and `save()`
  * `add_tag()`: useful when building / patching the XML
* overridden methods:
  * `make_xml()`: by default, will load from file
* derived classes:
  * `BuildNFOHandler` (virtual)
  * `MovieBuildNFOHandler`

## `Library` module:
* to be used as: `import resources.lib.library as Library`
* provides:
  * `get_details()` and `get_list()`
  * `JSONRPC_METHODS`: dictionary of useful JSON-RPC methods, organized by video type

## `BaseTask`:
* `__init__(task_family, video_type, ignore_script)`
* common skeleton for processing a single entry, or a list, typically:
  * `populate_entries()`
  * `load_script()`
  * loop through entries, and for each:
    * `get_nfo_handler()`
    * `on_nfo_loaded()`
    * `apply_script()` (optional, see `self.ignore_script`)
    * save, and if content actually changed:
      * `on_nfo_saved()`
  * `on_process_completed()`
  * notify user
* provides:
  * `get_nfo_handler()`: can be overridden to provide a fallback
  * `load_script()`
  * `apply_script()`
* overridden methods:
  * `populate_entries()`
  * `on_nfo_loaded()`, `on_nfo_saved()`, `on_nfo_failed()`
  * `on_process_completed()`

# Questions:
* where should we manage falling back to a different handler? Task?