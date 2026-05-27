# Charts in MAUI Blazor Hybrid App

A demonstration of [Blazor chart](https://www.syncfusion.com/blazor-components/blazor-charts) components integrated into a [.NET MAUI Blazor Hybrid](https://www.syncfusion.com/blogs/post/maui-blazor-hybrid-app-web-ui) application, showcasing data visualization across Android, iOS, macOS (Mac Catalyst), and Windows platforms.

## Overview

This project demonstrates how to build cross-platform native applications using .NET MAUI with Blazor, leveraging the power of s chart components for rich data visualization. The application provides interactive chart examples that work seamlessly on mobile and desktop platforms.

### Key Features

- **Cross-Platform Support**: Run the same codebase on Android, iOS, macOS, and Windows
- **Charts**: Multiple chart types including Column, Accumulation (Pie), Spline, and Area charts
- **Blazor Integration**: Use web technologies (Razor components, HTML, CSS) in a native app context
- **Responsive Design**: Charts automatically adapt to different screen sizes and orientations
- **Native Performance**: Direct access to platform-specific APIs while maintaining shared code

## Chart Types Included

1. **Column Chart** - Compare data across categories with vertical bars
2. **Accumulation Chart** - Visualize part-to-whole relationships using pie charts
3. **Spline Chart** - Display smooth curves connecting data points
4. **Area Chart** - Show trends over time with filled areas

## Prerequisites

* [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or later
* [Visual Studio Code](https://code.visualstudio.com/)
* [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) or later

## Getting Started

### Clone the repository

   ```bash
   git clone https://github.com/SyncfusionExamples/blazor-maui-charts.git
   cd blazor-maui-charts
   ```

### Run with Visual Studio

1. Open the solution file using Visual Studio 2022 or later.
2. Restore the NuGet packages by rebuilding the solution.
3. Build the project to ensure there are no compilation errors.
4. Run the project.

### Run with .NET CLI

```bash
# Restore dependencies
dotnet restore

# Run the project
dotnet run 
```

## Resources

- [Syncfusion Blazor Charts Documentation](https://blazor.syncfusion.com/documentation/chart/getting-started-with-maui-app)
- [Microsoft MAUI Documentation](https://learn.microsoft.com/en-us/dotnet/maui/)
