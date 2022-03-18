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
