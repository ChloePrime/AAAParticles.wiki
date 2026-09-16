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
- Configured in the metadata file.
- This allows you to send a trigger and delay the system level finalization of the emitter.
- Can be used to make effeks disappear more naturally, instead of a sudden disappear.
- **Only applicable to** `ParticleEmitterInfo`s that has a bound entity.
- Available since version 2.1


### Available Options:
- `trigger`: The trigger ID to trigger when the effect were to be destoryed without this config.
- `delay`: The delay between the visual finalization and the actual system level finalization, in ticks.


### Example Configuration:
```json
{
  "preload": false,
  "finalization": {
    "trigger": 3
    "delay": 3
  },
}
```