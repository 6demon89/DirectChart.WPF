# Changelog

All notable changes to **DirectChart.WPF** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-26

### Added
- Initial standalone release of **DirectChart.WPF** targeting `net10.0-windows`.
- Hardware-accelerated Direct3D 11 and Direct2D rendering engine with embedded HLSL shaders (`Grid.hlsl`, `Lines.hlsl`, `Area.hlsl`, `Scatter.hlsl`, `Bar.hlsl`).
- Full control suite: `D3DChartHost`, `D3DLineChartHost`, `NewD3DChartHost`, `D3DAreaChartHost`, `D3DStepChartHost`, `D3DScatterChartHost`, `D3DBarChartHost`, `D3DHistogramChartHost`, `D3DStemChartHost`, `D3DSplineChartHost`, `D3DRangeBandChartHost`, `D3DPieChartHost`, and `D3DRadarChartHost`.
- Axis preprocessors (`NumericAxis`, `TimeAxis`, `UnitAxis`), `BatchObservableCollection<T>`, `ChartSyncBus`, `ChartCommandRouter`, `ChartTelemetryBridge`, shared-memory IPC, Dark/Light theming (`RenderResource`), and `UiCcdLatencyGuard`.
- Standalone `DirectChart.WPF.Demo` benchmark and gallery application.
- Unit test suite in `DirectChart.WPF.Tests`.
- NuGet packaging metadata, XML documentation, symbol package (`.snupkg`), package icon, README embedding, and GitHub Actions CI/publish workflows.

