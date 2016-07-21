The config.json file handles configurations for youre nuget package create this file at the root of the scripts.

## Example
```
{
  "FileOrder": [
    "scriptA.cake",
    "scriptB.cake"
  ]
}
```

### Config Definitions
**FileOrder**: Defines a script load order, scriptA will load before scriptB.