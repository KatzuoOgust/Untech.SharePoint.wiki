**Contents**

1. [Project structure](#project-structure)
2. [Pre-requisites](#pre-requisites)
3. [Installation](#installation)

## Project structure

This project contains next main libraries:

Library                      | Description 
-----------------------------|-------------
**Untech.SharePoint.Common** | Defines data meta-models, query models. Contains common field converters and other common logic.
**Untech.SharePoint.Client** | Contains CSOM-specific code.
**Untech.SharePoint.Server** | Contains SSOM-specific code.


## Pre-requisites

* **Untech.SharePoint.Common** dependencies:
	* [Newtonsoft.Json](https://www.nuget.org/packages/newtonsoft.json/)
* **Untech.SharePoint.Client**:
	* Untech.SharePoint.Common
	* [Microsoft.SharePoint.Client.dll](https://www.nuget.org/packages/Microsoft.SharePointOnline.CSOM/). 
* **Untech.SharePoint.Server**:
	* Untech.SharePoint.Common
	* Microsoft.SharePoint.dll


## Installation

Installation will depend on object model you use: 

* **Client Object Model**: to install library and all dependencies, run the following [NuGet](https://nuget.org) command:

	```powershell
		Install-Package Untech.SharePoint.Client
	```	

* **Server Object Model**: to install library and all dependencies, use the following [NuGet](https://nuget.org) command:

	```powershell
		Install-Package Untech.SharePoint.Server
	```
