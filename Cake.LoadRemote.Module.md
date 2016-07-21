# Cake.LoadRemote.Module
___
Extends cake #load directive with nuget script capabilities.
Put .cake files in a nuget package and reference the nuget like this #load "nuget:?package=Some.Nuget.Package"
this will download and install the nuget package and reference the scripts where the #load directive is defined.
## Configs
___
The config.json file handles configurations for youre nuget package create this file at the root of the scripts.
### Example of a config.json file
___
`{`
  `"FileOrder": [`
    `"pub.cake",`
    `"lib.cake"`
  `]`
`}`
### Config Definitions
FileOrder: Defines a script load order, scriptA will load before scriptB.