# Contributing Code

1. Download this repo
1. Install `Net6.0`
1. Run all the tests

# Create a new Release

1. Update the `<VersionPrefix>x.x.x</VersionPrefix>` and `<VersionSuffix>-preview</VersionSuffix>` property in `src/Directory.Build.props`.
1. Commit message `#vx.x.x-preview`
1. Tag the commit `vx.x.x-preview`
1. Push commit and tags

Wait until the latest build goes green, at which point:

1. A new [Github Draft Release](https://github.com/jezzsantos/automate/releases) has been created, 
1. A new [NuGet release](https://www.nuget.org/packages/automate) has also been published

Final Step: Open the [Draft Release](https://github.com/jezzsantos/automate/releases), check the details, and Publish it.

## Install and test locally

To install the tool locally:

Either:

1. Build the solution in 'Release' build configuration.
> In the 'Release' configuration the dot net tool is built, packed and installed.

OR:

1. Package the nuget: `dotnet pack --configuration Release /p:Version=x.x.x-preview CLI/CLI.csproj`
1. Uninstall existing tool: `dotnet tool uninstall automate --global`
1. Install the local tool: `dotnet tool install automate --global --add-source CLI\nupkg --version x.x.x-preview`

## Publish to nuget.org:

The GitHub Action that has run in response to you pushing the tag, has already built and published the NuGet package to nuget.org.

https://www.nuget.org/packages/automate

MANUALLY: 

1. Package the nuget: `dotnet pack --configuration Release /p:Version=x.x.x-preview CLI/CLI.csproj`
1. Log into nuget.org, and upload the built package at: `src/CLI/nupkg`


## Create a GitHub Release

The GitHub Action that has run in response to you pushing the tag, has already created a GitHub release and published all artifacts.

MANUALLY: 

1. Create a new Draft Release: https://github.com/jezzsantos/automate/releases
1. Set the release title: `vx.x.x-preview`
1. Attach the build nupget package from `src/CLI/nupkg`
1. Download the `Win-x64 Binary`, `Linux-64 Binary` and `OSX-64 Binary` built artifacts from the last successful build (of the #vx.x.x-preview commit) at: https://github.com/jezzsantos/automate/actions
1. Attach those zip files to the draft release
1. Tick: pre-release
1. Publish release