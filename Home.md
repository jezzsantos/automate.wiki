Welcome to the automate wiki!

## Developer Notes

### Create a new version

1. Update the `<PackageVersion>x.x.x-preview</PackageVersion>` property in `CLI.csproj`.
1. Commit message `#vx.x.x-preview`
1. Tag the commit `vx.x.x-preview`
1. Push commit and tags

### Install and test locally

To install the tool locally:

1. Package the nuget: `dotnet pack --configuration Release /p:Version=x.x.x-preview CLI/CLI.csproj`
1. Uninstall existing tool: `dotnet tool uninstall --global automate`
1. Install the local tool: `dotnet tool install --global --add-source CLI\nupkg automate --version x.x.x-preview`

### Publish to nuget.org:

1. Package the nuget: `dotnet pack --configuration Release /p:Version=x.x.x-preview CLI/CLI.csproj`
1. Log into nuget.org, and upload the built package at: src/CLI/nupkg


### Create a GitHub Release

1. Create a new Draft Release: https://github.com/jezzsantos/automate/releases
1. Set the release title: `vx.x.x-preview`
1. Attach the build nupget package from `src/CLI/nupkg`
1. Build the other platform flavors:
  * `dotnet publish --configuration Release -p:PublishSingleFile=true --self-contained true --runtime osx-x64 CLI/CLI.csproj`
  * `dotnet publish --configuration Release -p:PublishSingleFile=true --self-contained true --runtime linux-x64 CLI/CLI.csproj`
1. Zip folder: `CLI/bin/Release/net5.0/osx-x64/publish/` and rename to: `osx-x64.zip`
1. Zip folder: `CLI/bin/Release/net5.0/linux-x64/publish/` and rename to: `linux-x64.zip`
1. Attach the zip files to the draft release
1. Tick: pre-release
1. Publish release
