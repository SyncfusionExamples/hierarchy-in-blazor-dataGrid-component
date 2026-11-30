# Hierarchy in Blazor DataGrid Component

## Overview

This sample demonstrates how to display hierarchical data using the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). The implementation presents related records in a parent-child grid structure where child grids can be displayed or hidden by using the expand and collapse functionality. This approach helps organize related datasets and allows users to navigate hierarchical information without leaving the current grid view.

## Features

- Displays data in a hierarchical grid structure.
- Shows child records within expandable parent rows.
- Allows users to expand and collapse hierarchy rows on demand.
- Demonstrates parent-child data relationships using nested DataGrid layouts.
- Uses local sample data for nested grids, so expanding rows does not depend on a cross-origin service.
- Organizes related information without requiring page navigation.
- Uses the Syncfusion Blazor DataGrid component for hierarchy visualization.
- Provides a reference implementation for displaying relational data in a hierarchical format.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`HierarchyGridSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `HierarchyGridSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

- `Pages/Home.razor` — contains the hierarchy grid implementation and parent-child grid configuration.
- `Models/EmployeeData.cs` — contains the employee data model used by the parent grid.
- `Layout/` — contains the app layout components (MainLayout, NavMenu).
- `wwwroot/` — static assets, including the Syncfusion theme and bootstrap styles.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid Hierarchy Grid documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/detail-template