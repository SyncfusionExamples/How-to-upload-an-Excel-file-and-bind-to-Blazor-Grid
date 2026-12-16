# How to Upload an Excel File and Bind to Blazor DataGrid

## Overview

This sample demonstrates how to upload an Excel workbook and bind the imported data to the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). The application reads spreadsheet content from an uploaded Excel file, converts the worksheet data into a format suitable for data binding, and displays the imported records within the DataGrid. This approach is useful in scenarios where users need to load external spreadsheet data into a web application for viewing, filtering, sorting, or further processing without requiring a database import step.

## Features

- **Excel file upload** - Demonstrates how to upload Excel files and display their data in the Syncfusion Blazor DataGrid.
- **Excel data binding** - Binds data extracted from uploaded Excel files to the DataGrid for structured visualization.
- **Dynamic Grid population** - Automatically populates Grid columns and rows based on the imported Excel data.
- **Spreadsheet data integration** - Enables users to work with Excel-based datasets directly within a Blazor application.
- **File selection support** - Allows users to browse and select Excel files from their local system for data import.
- **Structured data display** - Presents imported spreadsheet records in an organized, tabular format.
- **Interactive data exploration** - Enables users to view and analyze imported Excel data through the DataGrid interface.
- **Simplified data import workflow** - Reduces manual data entry by loading spreadsheet records directly into the application.
- **Syncfusion DataGrid integration** - Showcases how to display Excel file data using the Syncfusion Blazor DataGrid component.

## Prerequisites

- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/older-downloads/) or [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)
* [.NET 5.0](https://dotnet.microsoft.com/en-us/download/dotnet/5.0) or [.NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) or [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later

## How to run the project

**Visual Studio 2022** or **Visual Studio 2026**:

1. Checkout this project to a location in your disk.
2. Open the appropriate project from either:
   - `net-5.0` -> `ServerApp`
   - `net-7.0` or `net-10.0` -> `UploadingExcelFile`
3. Restore the NuGet packages.
4. Run the project.
5. Upload an Excel file through the application UI to populate the DataGrid.

**Visual Studio Code**:

1. Clone or download this repository.
2. Open the repository folder in Visual Studio Code.
3. Open the integrated terminal.
4. Ensure that you are in the repository root directory where the project file is located from either.
   - `net-5.0` -> `ServerApp`
   - `net-7.0` or `net-10.0` -> `UploadingExcelFile`
5. Restore the project dependencies:

```bash
dotnet restore
```

6. Run the application:

```bash
dotnet run
```
7. Open the local URL displayed in the terminal after the application starts.
8. Upload an Excel file to view the imported records in the DataGrid.

## Project structure

- `net-5.0/` - contains the .NET 5 implementation of the Excel upload and DataGrid binding sample.
- `net-7.0/` - contains the .NET 7 implementation of the Excel upload and DataGrid binding sample.
- `net-10.0/` - contains the .NET 10 implementation, using the Blazor Web App structure with the latest Syncfusion Blazor packages.
- `Pages/` - contains the Blazor page that hosts the file upload workflow and DataGrid rendering logic.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/overview

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
