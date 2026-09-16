# Metadata File:
Effeks can have a metadata file that stores extra information, similar to vanilla PNG's mcmeta files.
Metadata files should be places in the same folder with the target effek, and has a file name of `<efkefc file name> + ".mcmeta"`.
e.g. The metadata file for an effek named "example.efkefc" should be named to "example.efkefc.mcmeta".

### Basic Metadata Functionalities:
- `preload`: If true, the effek is loaded on resource pack loading, otherwise effeks will be loaded when played the first time.
- `size`: An reference size for the effek. Not used by AAAP itself, useful for other addons mods that wants to use AAAP.

### Example Metadata File:
```json
{
  "preload": false,
  "size": 5
}
```

# Effek Finalization:
- This allows you to send a trigger and delay the finalization of the emitter.
- Can be used to make effeks disappear more naturally, instead of a sudden disappear.
- Available since version 2.1