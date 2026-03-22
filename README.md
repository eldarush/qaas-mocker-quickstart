# qaas-mocker-quickstart

This branch contains the YAML-configured QaaS.Mocker quick start used by the docs.

## Run

```bash
dotnet restore DummyAppMock.sln --configfile NuGet.config
dotnet run --project DummyAppMock/DummyAppMock.csproj -- lint mocker.qaas.yaml
dotnet run --project DummyAppMock/DummyAppMock.csproj -- run mocker.qaas.yaml
```

## Included

- `DummyAppMock/mocker.qaas.yaml` for the mock configuration
- `DummyAppMock/Processors/ServerDataProcessor.cs` for the local transaction processor
- `DummyAppMock/ServerData/sample.json` for the filesystem-backed response body
- `chart/` for the native Helm deployment example
