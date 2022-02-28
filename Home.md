Welcome to the automate wiki!

## Developer Notes

To install the tool locally:

1. create nuget package: `dotnet pack --configuration Release /p:Version=x.x.x-preview --no-build src/CLI/CLI.csproj`
1. install local tool: `dotnet tool install --global --add-source src\CLI\nupkg automate --version x.x.x-preview`
