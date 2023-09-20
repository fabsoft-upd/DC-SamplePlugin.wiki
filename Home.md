# FabSoft Document Companion API Overview

The FabSoft Document Companion API allows plugins to automate and control how documents are delivered. Combining these features provide a user-friendly experience that is capable of simplifying complex tasks with great accuracy.

## Getting Started

**Requirements**

* The API requires that the FabSoft Document Companion product is installed on your system. 
  * [FabSoft Document Companion Product Page] and [Download Link](https://www.fabsoft.com/portal/customers-and-orders/downloads/)
* The FabSoft Document Companion product requires Windows 8, 8.1, 10, or 11.
* The FabSoft Document Companion product requires a free 60 day evaluation or a license code.
* <img src="images/warning_b_64.png" width="16" height="16"> Visual Studio must be run as an administrator with elevated rights. Otherwise, it may not have the required permissions to update the files in the FabSoft Document Companion Plugins folder. To launch it with elevated rights, right click on the Visual Studio shortcut, and select **Run as Administrator**.

***

To begin using the API:
1. Create a project of type **Class Library**. C# is recommended for simplicity, as the samples provided here are written in C#. However, VB.NET could also be used.
2. Under your project, add a reference to the file **"C:\Program Files\FabSoft-Document-Companion\DocComp UI\Document_Companion_Api.dll"**
3. Set the **Copy Local** property of the **FabSoftUpd.dll** reference to **False**.
4. Add a new class to the project.
5. Add the import statements for the namespaces that will be used.
   * `using Document_Companion.Api;`

6. Specify that the new class that implements the API's **IPlugin** interface. For example, if the new class is named `NewPlugin`, the declaration would resemble:  
   * `public class NewPlugin : IPlugin`
7. Begin configuring the required properties and methods to build the plugin. Refer to the detailed sections of the documentation for further details and examples.

# IPlugin interface


**Notes:**
* All classes that implement the IPlugin interface from the API will attempt to be loaded by the product automatically.
  * Because of this, a single Class Library DLL can contain multiple implementations of the API.
* Each function defined in the IPlugin interface is called only once, during the loading of the Document Companion application.

***

* `void Initialize(IDocumentCompanion docComp);` - Initializes the plugin while providing access to an instance of the `IDocumentCompanion` interface. The IDocumentCompanion interface can be used to make requests to the Document Companion application. Storing the `IDocumentCompanion` as a private instance variable in your plugin will allow you to access it from any required events. More information on the `IDocumentCompanion` interface can be found below.
* `List<SettingsPanel> GetSettingsMenuScreens();` - This function is used to provide any desired settings panels to the Document Companion application. The `SettingsPanel` class controls how the settings are displayed, saved, and validated.
* `List<MenuItem> GetSingleFileMenu();` - This function is used to provide a list of context menu items available when the user right clicks on an entry in the "Available Files" list while only 1 file is selected.
* `List<MenuItem> GetMultiFileMenu();` - This function is used to provide a list of context menu items available when the user right clicks on an entry in the "Available Files" list while more than 1 file is selected.
* `List<MenuItem> GetSinglePageMenu();` - This function is used to provide a list of context menu items available when the user right clicks on an entry in the "Pages" list while only 1 page is selected.
* `List<MenuItem> GetMultiPageMenu();` - This function is used to provide a list of context menu items available when the user right clicks on an entry in the "Pages" list while more than 1 page is selected.
* `List<ActionOptions> GetActionButtons();` - This function is used to provide a list of "Action" buttons that are available on the ribbon at the top of the screen. Actions may perform a process with or without a document open, and may not necessarily submit the document to a destination. There are several classes that inherit from the `ActionOptions` abstract class: 
  * `SingleActionButton` - A simple button
  * `DropDownActionButton` - A large button that displays a dropdown menu to select from. The large button displays the dropdown when clicked.
  * `SplitActionButton` - A large button combined with a drop down menu to select from. The large button executes an action when clicked.
* `List<ActionOptions> GetSubmitButtons();` - This function is used to provide a list of "Submit" buttons that are available on the ribbon at the top of the screen. Submit buttons may perform a process with or without a document open, and are typically used to submit the document to a destination. There are several classes that inherit from the `ActionOptions` abstract class: 
  * `SingleActionButton` - A simple button
  * `DropDownActionButton` - A large button that displays a dropdown menu to select from. The large button displays the dropdown when clicked.
  * `SplitActionButton` - A large button combined with a drop down menu to select from. The large button executes an action when clicked.
 
# Available IDocumentCompanion properties

* `string ApplicationVersion { get; }` - Provides the version of the Document Companion installation.
* `string ApplicationPath { get; }` - Provides the path to the Document Companion UI executable.
* `int ApplicationProcessId { get; }` - Provides the Process ID of the running application
* `string ApplicationPackagePath { get; }` - Provides the Package Path (when available via the Microsoft Store)
* `string ApplicationPackageFullName { get; }` - Provides the Package Full Name (when available via the Microsoft Store)
* `string ApplicationPackageFamilyName { get; }` - Provides the Package Family Name (when available via the Microsoft Store)
* `bool HasPendingChanges { get; }` - Provides information on whether the currently opened document has pending changes that have not been committed.
* `bool HasUnsavedChanges { get; }` - Provides information on whether the currently opened document has unsaved changes.
* `System.Windows.Window MainWindow { get; }` - Provides access to the main window of the application. This is helpful for several purposes, one being setting the owner of dialogs when they are displayed.

# Available IDocumentCompanion methods

* `bool ArgumentExists(string argumentName);` - Check if the specified argument was supplied when launching the application.
* `string GetArgumentByName(string argumentName);` - Get the value of the specified argument if it was supplied when launching the application.
* `void SaveOpenedDocumentAsPdf(Stream outputStream, bool rasterize = false);` - Saves the document as a PDF to the supplied Stream. The optional rasterize parameter can be used to force the PDF to contain a rasterized image (no vector data). 
* `void SaveOpenedDocumentAsTiff(Stream outputStream);` - Saves the document as a TIFF to the supplied Stream. 
* `System.Drawing.Image GetPageAsImage(int pageNumber);` - Gets an image of the specified page from the currently opened document.
* `ImageSource GetPageAsImageSource(int pageNumber);` - Gets an ImageSource of the specified page from the currently opened document.
* `string OcrPage(int pageNumber);` - Gets the OCR text from the specified page from the currently opened document.
* `string OcrPage(int pageNumber, System.Drawing.RectangleF? areaInches = null);` - Gets the OCR text from the specified page and specified area (in inches) from the currently opened document.
* `List<string> GetSelectedFilePaths();` - Gets the list of currently selected entries from the "Available Files" list.
* `List<int> GetSelectedPageNumbers();` - Gets the list of currently selected page numbers from the "Pages" list. Note: They order of page numbers is not guaranteed to be in numerical order. Sort them if required.
* `string GetOpenedDocumentName();` - Gets the name of the file of the currently opened document.
* `string GetOpenedDocumentFilePath();` - Gets the file path of the currently opened document.
* `int? GetOpenedDocumentPageCount();` - Gets the number of pages in currently opened document.
* `void CloseDocument();` - Closes the currently opened document.
* `void OpenDocument(string filePath);` - Opens an XPS document and loads all thumbnails.
* `void BeginOpenDocument(string filePath);` - Opens an XPS document. Does not wait to load all thumbails.
* `List<string> GetAvailableDocuments();` - Gets the list of file paths from the "Available Files" list.
* `List<string> ImportDocuments(List<string> filePaths, bool deleteAfterImport);` - Imports any supported files to the "Available Files" list. Returns the list of imported XPS files (not available when the file is imported via printer). These XPS file paths can then be used with the OpenDocument(string filePath)` method.
* `int? GetOpenedPageNumber();` - Gets the currently opened page number.
* `void OpenPage(int pageNumber);` - Opens the specified page number from the currently opened document.

* `bool TryGetSetting(string settingName, out string value);` - Reads a saved setting. Document Companion automatically reads these values from the registry. There are several overloads for other value types. Returns true if the value was successfully read. If required, a more complex setting can be serialized to a string.
  * `bool TryGetSetting(string settingName, out int value);`
  * `bool TryGetSetting(string settingName, out double value);`
  * `bool TryGetSetting(string settingName, out decimal value);`
  * `bool TryGetSetting(string settingName, out float value);`
  * `bool TryGetSetting(string settingName, out long value);`
  * `bool TryGetSetting(string settingName, out bool value);`

* `void PutUserSetting(string settingName, string value);` - Stores a setting. Document Companion automatically stores these values in the registry. There are several overloads for other value types. If required, a more complex setting can be serialized to a string.
  * `void PutUserSetting(string settingName, int value);`
  * `void PutUserSetting(string settingName, double value);`
  * `void PutUserSetting(string settingName, decimal value);`
  * `void PutUserSetting(string settingName, float value);`
  * `void PutUserSetting(string settingName, long value);`
  * `void PutUserSetting(string settingName, bool value);`

# API Samples

This documentation will cover some of the methods available in the API. Using these capabilities, the API will allow you to:

* [Create Action Buttons.](1.1-Create-Action-Buttons)
* [Create Submit Buttons.](1.2-Create-Submit-Buttons)
* [Create File Context Menu Entries.](1.3-Create-File-Context-Menu-Entries)
* [Create Page Context Menu Entries.](1.4-Create-Page-Context-Menu-Entries)
* [Create Settings Panels.](1.5-Create-Settings-Panels)


