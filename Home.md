# FabSoft Document Companion API Overview

The FabSoft Document Companion API allows plugins to automate and control how documents are delivered. Combining these features provide a user-friendly experience that is capable of simplifying complex tasks with great accuracy.

## Getting Started

**Requirements**

* The API requires that the FabSoft Document Companion product is installed on your system. 
  * [FabSoft DAD Product Page](https://www.fabsoft.com/document-capture/) and [Download Link](https://www.fabsoft.com/portal/customers-and-orders/downloads/)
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

# API Samples

This documentation will cover some of the methods available in the API. Using these capabilities, the API will allow you to:

* [Create Action Buttons.]
* [Create Submit Buttons.]
* [Create File Context Menu Entries.]
* [Create Page Context Menu Entries.]
* [Create Settings Panels.]

**Notes:**
* All classes that implement the IPlugin interface from the API will attempt to be loaded by the product automatically.
  * Because of this, a single Class Library DLL can contain multiple implementations of the API.


