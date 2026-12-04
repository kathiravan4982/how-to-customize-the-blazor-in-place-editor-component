# How to Customize the Blazor In-Place Editor Component

A quick start Blazor project that shows how to customize the Syncfusion Blazor In-Place Editor component by setting different colors for input values and adding dotted lines below the value. This project also includes a code snippet to add save and cancel buttons, hide them, and disable editing mode.

**Example**: https://blazor.syncfusion.com/demos/in-place-editor/overview?theme=bootstrap5

**Documentation**:  

https://blazor.syncfusion.com/documentation/in-place-editor/buttons

https://blazor.syncfusion.com/documentation/in-place-editor/style

https://blazor.syncfusion.com/documentation/in-place-editor/how-to/disable-edit-mode


## Prerequisites

* [Visual Studio 2022 (17.14 or later)](https://visualstudio.microsoft.com/vs/) or [Visual Studio Code](https://code.visualstudio.com/)
* [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## How to run the project

* Checkout this repository in your local disk.
* Open the `CustomizingInPlaceEditor.csproj` project in Visual Studio / Visual Studio Code, or run `dotnet restore` and `dotnet run` from the repository folder.
* Run the project.

## Expected output

The home page shows the label "Enter your name :" next to a Syncfusion Blazor In-Place Editor holding the value "Andrew", shown in red, 18px text with a green dotted underline. Editing is disabled (`Disabled` is set), and the Save and Cancel buttons are hidden (`ShowButtons="false"`). The editor uses a `SfTextBox` as its edit control.

## Dependencies

No extra setup is needed beyond the .NET 10 SDK and NuGet access to restore the `Syncfusion.Blazor.InPlaceEditor` and `Syncfusion.Blazor.Themes` packages. Newer Syncfusion Blazor versions need a license key, so register one if a license banner appears.
