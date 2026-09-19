# Metadata File
Effeks can have a metadata file that stores extra information, similar to vanilla PNG's mcmeta files.
Metadata files should be places in the same folder with the target effek, and has a file name of `<efkefc file name> + ".mcmeta"`.
e.g. The metadata file for an effek named "example.efkefc" should be named to "example.efkefc.mcmeta".

### Basic Metadata Functionalities
- `preload`: If true, the effek is loaded on resource pack loading, otherwise effeks will be loaded when played the first time.
- `size`: An reference size for the effek. Not used by AAAP itself, useful for other addons mods that wants to use AAAP.

### Example Metadata File
```json
{
  "preload": false,
  "size": 5
}
```

# Effek Finalization
- Available since version 2.1
- Configured in the metadata file.
- This allows you to send a trigger and delay the system level finalization of the emitter.
- Can be used to make effeks disappear more naturally, instead of a sudden disappear.
- **Only applicable to** `ParticleEmitterInfo`s that has a bound entity.


### Available Options
- `trigger`: The trigger ID to trigger when the effect were to be destoryed without this config.
- `delay`: The delay between the visual finalization and the actual system level finalization, in ticks.


### Example Configuration
```json
{
  "preload": false,
  "finalization": {
    "trigger": 3
    "delay": 100
  },
}
```

# Effek Routing
- Available since version 2.3
- Configured in the metadata file.
- Config format is a map from quality levels (as keys) to per level options (as values).
- Allows to route to another effek based on quality settings.
- Allows downstream users to play lower quality (more performant) variants on lower graphisc settings.

### Quality Levels

There are 5 hardcoded quality levels.

- `lowest`  (0)
- `low`     (1)
- `medium`  (2)
- `high`    (3)
- `highest` (4)

Currently (2.3.0-beta.1), quality levels are based on a score system that considers both particle settings and graphics level.

##### Vanilla Particle Settings to Particle Scores

- `minimal` -> `0`
- `decreased` -> `2`
- `all` -> `3`

##### Vanilla Graphisc Settings to Particle Scores

- `fast` -> `0`
- `fancy` -> `1`
- `fabulous` -> `1`

### Route Algorithm

- If one level is not configured, the router will try to route to higher levels that has configured.
- Target IDs and params & triggers are routed separately.
- If no matched target ids are found, the unrouted definition will be played.
- If no matched params & triggers are found, nothing extra happens.

### Per Level Options
Can either be a resource location pointing to another effek, or have the following entries:
- `target`: a resource location pointing to another effek.
- `params`: Additional dynamic inputs sent to the routed effek.
- `triggers` Additional triggers triggered whenn the routed effek is played.

### Example Configuration
```json
{
  "preload": false,
  "routing": {
    "low": "your_mod_id:path/to/your/effek/low",
    "high": {
      "target": "your_mod_id:path/to/your/effek/high",
      "params": {
        "0": 0.5
      },
      "triggers": [3]
    }
  }
}
```

