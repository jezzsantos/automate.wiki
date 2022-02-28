Welcome to the automate wiki!

## Developer Notes

To install the tool locally:

1. Update the `<PackageVersion>x.x.x-preview</PackageVersion>` property in `CLI.csproj`.
1. Commit message `#vx.x.x-preview`
1. Package the nuget: `dotnet pack --configuration Release /p:Version=x.x.x-preview --no-build src/CLI/CLI.csproj`
1. Uninstall existing tool: `dotnet tool uninstall --global automate`
1. Install the local tool: `dotnet tool install --global --add-source src\CLI\nupkg automate --version x.x.x-preview`
