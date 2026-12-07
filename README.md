# How to Customize the Syncfusion Blazor In-Place Editor Component

## Overview

This sample demonstrates how to customize the Syncfusion [Blazor In-Place Editor](https://www.syncfusion.com/blazor-components/blazor-in-place-editor) component. It shows how to style the displayed value, customize the Save and Cancel buttons, hide the buttons, and disable the editing mode.

The project is a standalone Blazor WebAssembly application that targets .NET 10.

## Key Features

- Uses the Syncfusion Blazor In-Place Editor component (`SfInPlaceEditor`) for inline text editing.
- Two-way binds the editor value using the `@bind-Value` directive.
- Uses the Syncfusion Blazor TextBox component (`SfTextBox`) as the editor input control through the `EditorComponent` template.
- Styles the displayed value with red 18px text and a green dotted bottom border by overriding the `.e-editable-value` CSS class.
- Customizes the Save and Cancel buttons with `InPlaceEditorSaveButton` and `InPlaceEditorCancelButton`, setting the `Content` and `CssClass` (`e-outline`) properties.
- Hides the Save and Cancel buttons by setting `ShowButtons="false"`.
- Disables editing mode through the `Disabled` property.
- Initializes the editor with a default value (`Andrew`).
- Includes Counter and Weather pages from the standard Blazor WebAssembly template.
- The Weather page loads sample data from `wwwroot/sample-data/weather.json` using `HttpClient.GetFromJsonAsync`.

## Prerequisites

- [Visual Studio 2022 (17.14 or later)](https://visualstudio.microsoft.com/vs/) or [Visual Studio Code](https://code.visualstudio.com/)
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## How to Run the Project

**Visual Studio 2022**

1. Clone or download this repository.
2. Open the `CustomizingInPlaceEditor.csproj` project.
3. Restore all NuGet packages.
4. Build the project.
5. Run the application using **Ctrl+F5**.

**Visual Studio Code**

1. Clone or download this repository.
2. Open the repository folder in Visual Studio Code.
3. Open the integrated terminal.
4. Navigate to the project directory.

```bash
dotnet restore
dotnet run
```

5. Open the local application URL displayed in the terminal after the application starts.

## Project Structure

- `Pages/Home.razor` — Primary sample page demonstrating the customized `SfInPlaceEditor`.
- `Pages/Weather.razor` — Weather forecast page that reads `wwwroot/sample-data/weather.json`.
- `Layout/` — Main layout and navigation menu.
- `Program.cs` — Application startup and Syncfusion service registration.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Online demo: https://blazor.syncfusion.com/demos/in-place-editor/overview?theme=bootstrap5
- Documentation: [Buttons](https://blazor.syncfusion.com/documentation/in-place-editor/buttons), [Style](https://blazor.syncfusion.com/documentation/in-place-editor/style), [Disable edit mode](https://blazor.syncfusion.com/documentation/in-place-editor/how-to/disable-edit-mode)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications. Newer Syncfusion Blazor versions require a license key, so register one if a license banner appears.
