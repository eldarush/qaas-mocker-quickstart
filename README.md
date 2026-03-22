# qaas-mocker-quickstart

This branch contains the code-configured QaaS.Mocker quick start used by the docs.

## Run

```bash
dotnet restore DummyAppMock.sln --configfile NuGet.config
dotnet run --project DummyAppMock/DummyAppMock.csproj
```

## Included

- `DummyAppMock/Program.cs` for the code-first mock configuration
- `DummyAppMock/Processors/ServerDataProcessor.cs` for the local transaction processor
- `DummyAppMock/ServerData/sample.json` for the filesystem-backed response body
- `chart/` for the native Helm deployment example
