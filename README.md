This is one of my moonlight projects.
Its goal is to provide a class library with generic collections that are not 
covered by .NETs own collection class libraries.

The one and only currently implemented is BinaryHeap  
(to implement PriorityQueue pattern).

The library targets .NET 10, .NET 5, .NET Standard 2.0, and .NET Framework 4.0.

This library is published [on NuGet](https://www.nuget.org/packages/Collections/).

## Publishing

Pushing a version tag matching the package version (for example `v5.1.0`) runs the `Publish to NuGet.org` workflow. Configure NuGet.org trusted publishing for this repository and workflow, and set the repository Actions variable `NUGET_USER` to the NuGet.org account name. The workflow uses OIDC to obtain a temporary publishing key, tests on .NET 10, then publishes the NuGet package and its symbols. No long-lived NuGet API key secret is required.
