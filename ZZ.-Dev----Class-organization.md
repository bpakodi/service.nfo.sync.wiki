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
* common skeleton for processing a single entry, or a list
  * load script
  * loop through entries, and for each:
    * optionally apply script (see `self.ignore_script`)
    * call overloaded `process_entry()`
  * call post process method 
* provides:
  * `load_script()`
  * `apply_script()`
* overridden methods:
  * `get_entries()`
  * `process_entry()`

# Questions:
* where should we manage falling back to a different handler?