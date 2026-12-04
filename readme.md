# uSync.AI

[![uSync.AI versions](https://releases.jumoo.co.uk/badges/versions/uSync.AI.svg)](https://releases.jumoo.co.uk/package.html?name=uSync.AI)
[![uSync.AI downloads](https://releases.jumoo.co.uk/badges/downloads/uSync.AI.svg)](https://www.nuget.org/packages/uSync.AI)

uSync and uSync.Complete support for [Umbraco.AI](https://docs.umbraco.com/ai-in-umbraco).
Sync AI connections, profiles, contexts, guardrails, settings, prompts and agents between
environments as files, push and pull them with uSync.Complete, and let AI agents run uSync.

## Packages

| Package | What it does | Needs |
| --- | --- | --- |
| `uSync.AI` | Meta package: installs the four packages below | uSync, Umbraco.AI, Umbraco.AI.Prompt, Umbraco.AI.Agent |
| `uSync.AI.Sync` | Handlers and serializers for connections, profiles, contexts, guardrails and settings | uSync, Umbraco.AI |
| `uSync.AI.Prompt` | Handler and serializer for prompts | Umbraco.AI.Prompt |
| `uSync.AI.Agent` | Handler and serializer for agents | Umbraco.AI.Agent |
| `uSync.AI.Tools` | Agent tools: uSync report, export and import, checked against the user's uSync access | uSync, Umbraco.AI |
| `uSync.Complete.AI` | Meta package: `uSync.AI` plus `uSync.AI.Complete` | uSync.Complete |
| `uSync.AI.Complete` | Push and pull AI items between servers, and agent tools for the publisher | uSync.Complete |

If you only use part of Umbraco.AI, install the individual packages instead of a meta package.

## Status

In development. Nothing is published yet. Every package in the table is in place.

## Building

```
dotnet build uSync.AI-CI.slnx
dotnet test uSync.AI-CI.slnx
```

`uSync.AI.slnx` adds the `uSync.AI.Site` test site. See `dist/build-package.ps1` for packaging.

## License

[MPL-2.0](LICENSE)
