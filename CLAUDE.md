# Tibber.SDK.NET

`Tibber.Sdk`, the public .NET client for the Tibber GraphQL API, published on nuget.org. Developers outside Tibber use
it, and this repo is public. Internal hostnames, internal service and repo names, ticket ids and internal process
(deploy tooling, chat channels) stay out of code, docs, ADRs, commit messages and pull request bodies.
Org-wide conventions come from the `fa-platform-plugin` skills enabled in `.claude/settings.json`; start with
`engineering-conventions`.

## Layout

| Path | What it is |
|---|---|
| `src/Tibber.Sdk/TibberApiClient.cs` | `TibberApiClient`: the query and mutation calls, and starting and stopping real-time listeners |
| `src/Tibber.Sdk/GeneratedEntities.cs` | Query builders and entities generated from the API schema with GraphQlClientGenerator. Don't edit by hand: regenerate as in the README's "Generating classes using schema introspection" |
| `src/Tibber.Sdk/QueryBuilderExtensions.cs` | Hand-written query shortcuts on top of the generated builders |
| `src/Tibber.Sdk/RealTimeMeasurementListener.cs`, `RealTimeMeasurement.cs` | The websocket subscription for live measurements from a Pulse or Watty |
| `README.md` | Usage docs; packed into the nupkg and shown on nuget.org |

## Commands

```sh
dotnet build -c Release src/Tibber.Sdk/Tibber.Sdk.csproj   # both targets, netstandard2.0 and net45; also writes the .nupkg
```

There are no tests and no CI build: the only workflow is the repo validator. Build before pushing.

## Conventions

- **ADR before architecture.** A breaking change to the public API (`TibberApiClient`, the query builders, `RealTimeMeasurement`), dropping a target framework or a new dependency needs an ADR in `docs/decisions/`, committed in the same PR as the code.
- Code must build for both `netstandard2.0` and `net45`; the csproj defines `NETFRAMEWORK` for `net45`, and code that only works on one of them goes under `#if`.
- Releasing is manual (README, "Publishing nuget"): bump `<Version>` in the csproj and the version in the README's install line together.
- `.editorconfig`: 4-space indent, lines up to 220 characters.
