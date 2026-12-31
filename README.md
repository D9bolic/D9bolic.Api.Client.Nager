# Api.Client.Nager

Part of the D9bolic suite, split out from the monorepo (init commit: "monorepo segregation").

## Layout

- `src/` - product projects (nesting preserved)
- `tests/` - unit and integration tests
- `.azure-pipelines/` - CI pipelines (Azure DevOps YAML)
- `docs/` - product documentation (moved from the monorepo wiki)

## Build

```powershell
dotnet restore Api.Client.Nager.sln
dotnet build Api.Client.Nager.sln -p:SkipServiceCommands=true
dotnet test Api.Client.Nager.sln
```

Cross-repository dependencies are declared as git submodules (see `.gitmodules` once populated).
