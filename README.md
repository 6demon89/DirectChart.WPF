# DirectChart.WPF

Hardware-accelerated **Direct3D 11** and **Direct2D** charting library for WPF, powered by [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows). Designed to render **500,000+ raw data points at 60+ FPS with zero aggregation**.

## Features

- **Zero-Aggregation GPU Pipeline**: Uploads raw series buffers directly to Direct3D 11 structured buffers and renders with embedded HLSL shaders (`Lines.hlsl`, `Area.hlsl`, `Bar.hlsl`, `Scatter.hlsl`, `Grid.hlsl`) — no external shader files required on disk.
- **Crisp Direct2D / DirectWrite Overlays**: Resolution-aware plot borders, adaptive axis ticks, reference lines, pinned annotations, hover crosshairs, tooltips, measurement ruler, box-zoom selection, legend, overview minimap, and FPS HUD.
- **Rich Chart Control Suite**:
  - `D3DChartHost` (unified multi-series XY chart)
  - `D3DLineChartHost`, `NewD3DChartHost`, `D3DAreaChartHost`, `D3DStepChartHost`
  - `D3DScatterChartHost`, `D3DBarChartHost`, `D3DHistogramChartHost`
  - `D3DStemChartHost`, `D3DSplineChartHost`, `D3DRangeBandChartHost`
  - `D3DPieChartHost` (pie / donut), `D3DRadarChartHost`
- **Interactive Navigation & MVVM Support**: Wheel zoom anchored at cursor, left-drag pan, right-drag box zoom, undo/redo zoom history, auto-fit Y, `ChartCommandRouter`, and zero-allocation `ChartTelemetryBridge`.
- **Multi-Chart Sync & IPC**: `ChartSyncBus` for linked X-axis pan/zoom across charts, plus optional memory-mapped shared-memory IPC (`SharedChartDataWriter` / `SharedChartDataReader`).
- **Theming & Custom Palettes**: Built-in Dark and Light modes via `RenderResource.Instance`, plus custom color palette support.
- **Low-Latency Scheduling Guard**: `UiCcdLatencyGuard` pins the process/UI thread to an optimal CPU CCD / P-core domain, disables EcoQoS throttling, registers MMCSS (`Games`), and enables 1 ms timer resolution.

## Requirements

- Windows with Direct3D 11 capable GPU (falls back to WARP software rendering in headless environments)
- .NET 10 (`net10.0-windows`) with WPF

## Installation

```bash
dotnet add package DirectChart.WPF
```

## Quick Start

### XAML

```xml
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:charts="clr-namespace:DirectChart.WPF.Controls;assembly=DirectChart.WPF">
    <charts:D3DChartHost SeriesCollection="{Binding Series}"
                         ChartType="Line"
                         LineThickness="2"
                         ShowGrid="True"
                         ShowCrosshair="True"
                         ShowLegend="True"
                         ShowMinimap="True"
                         XValueDisplayFormat="{Binding XAxis}"
                         YValueDisplayFormat="{Binding YAxis}" />
</Window>
```

You can also use the mapped XML namespace URI:

```xml
xmlns:dc="http://schemas.directchart.wpf/2026/xaml"
```

### C#

```csharp
using System.Collections.ObjectModel;
using DirectChart.WPF;
using DirectChart.WPF.Axes;
using DirectChart.WPF.Models;

var series = new ObservableCollection<ChartSeries>();
var s = new ChartSeries("ch1", "Sensor 1");
s.Append(0.0, 21.5f);
s.Append(1.0, 22.1f);
series.Add(s);

IAxisPreprocessor xAxis = new TimeAxis();
IAxisPreprocessor yAxis = new UnitAxis("Temperature", " °C");
```

## Running the Demo App

`DirectChart.WPF.Demo` includes a **500K Benchmark Lab** (live parallel timer seeder, 100K/500K/1M bulk presets, shader/overlay toggles, PNG export) and a **Multi-Chart Synced Gallery** (Area, Scatter, Histogram, Donut, and Radar charts):

```bash
dotnet run --project DirectChart.WPF.Demo
```

## Building, Testing & Packing

```bash
dotnet restore DirectChart.WPF.slnx
dotnet build DirectChart.WPF.slnx -c Release --no-restore
dotnet test DirectChart.WPF.Tests/DirectChart.WPF.Tests.csproj -c Release --no-build
dotnet pack DirectChart.WPF/DirectChart.WPF.csproj -c Release --no-build -o artifacts
```

This generates both `artifacts/DirectChart.WPF.<version>.nupkg` and the symbol package `artifacts/DirectChart.WPF.<version>.snupkg`.

## Publishing to NuGet.org

### Manual Publish

```bash
dotnet nuget push artifacts/DirectChart.WPF.1.0.0.nupkg --api-key YOUR_API_KEY --source https://api.nuget.org/v3/index.json --skip-duplicate
```

### Automated Release (GitHub Actions)

1. Add a repository secret named `NUGET_API_KEY` containing your NuGet.org API key.
2. Push a version tag (e.g., `git tag v1.0.0 && git push origin v1.0.0`) or manually run the **Publish NuGet** workflow with a version input.

The workflow builds in Release, runs all unit tests, packs `.nupkg` and `.snupkg`, pushes them to NuGet.org, and attaches the packages to a GitHub Release when triggered by a tag.

## License

MIT — see [LICENSE.txt](LICENSE.txt).