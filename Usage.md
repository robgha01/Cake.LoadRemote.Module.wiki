Put .cake files in a nuget package and reference the nuget like this #load "nuget:?package=Some.Nuget.Package"
```
Task("Build-Nuget")
    .Does(() =>
{
});
#load "nuget:?package=Some.Nuget.Package"
```