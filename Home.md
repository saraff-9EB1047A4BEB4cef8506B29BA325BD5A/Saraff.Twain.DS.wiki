# Saraff.Twain.DS
Saraff.Twain.DS is the skillful class library which allows you to design drivers (a Data Source) of flatbed scanner, web and digital camera and any other TWAIN device from .NET environment. You can use this library in your programs written in any programming languages compatible with .NET technology. 
## Features:
* TWAIN specification 1.x / 2.x compatible
* Programming environments: .NET Framework 4.0 or higher
* Full support for x86 and x64 platforms
* This is a fully-managed .NET library to guarantee the fast working in .NET Framework
* Supports Native, Buffered Memory, Disk File and Memory File image transfer mode
## Saraff.Twain.DS was tested and has examples of use for:
* Microsoft Visual 2010
* Microsoft Visual 2015
## Supported frameworks:
* **CLR v4.0**: .net 4.0 / 4.5 / 4.6
## System requirements:
* .NET Framework
## Supported platforms:
* Windows 2003 / Vista / 2008 / 7 / 8 / 10, 32-bit / 64-bit

[NuGet package](https://www.nuget.org/packages/Saraff.Twain.DS/) is available.

## Samples:
* [[Saraff.Twain.DS.Screen | content/Saraff.Twain.DS.Screen.zip]] **(NEW. 22.09.2016)** ([TWAIN Certified Driver](https://resource.twain.org/twain-certified-drivers/entry/1536/))

[[content/Home_Saraff.Twain.DS.Screen.jpg]]

**Figure 1 - Saraff.Twain.DS.Screen on Windows 10 x64**

# TWAIN Specification 
Saraff.Twain.DS implements [TWAIN 2.3 Specification](http://twain.org/scanner-application-developers/specification-and-tools.html). Explanation of [specification](http://twain.org/scanner-application-developers/specification-and-tools.html) is not the purpose of this project. Here will be explained features of the implementation of TWAIN specification.

# Contents
* Introduction
	* [Elements of TWAIN](Elements-of-TWAIN)
	* [Installation of the Data Source Manager](Installation-of-the-Data-Source-Manager)
* The Saraff.Twain.DS
	* [The structure of a Source](The-structure-of-a-Source)
	* [The framework of a Source](The-framework-of-a-Source)
	* The metadata (attributes) of a Source
		* [DataSourceService Category](DataSourceService-Category)
		* [DataSource Category](DataSource-Category)
		* [ImageDataSourceService Category](ImageDataSourceService-Category)
		* [XferEnvironment Category](XferEnvironment-Category)
		* [DataSourceCapability Category](DataSourceCapability-Category)
		* [Capability Category](Capability-Category)
	* Capabilities
		* [The list of implemented capabilities](The-list-of-implemented-capabilities)
		* [Adding new capabilities](Adding-new-capabilities)
* [Minimal Implementation](Minimal-Implementation)
* [Minimal Implementation with a Saraff.Twain.DS.BitmapSource](Minimal-Implementation-with-a-Saraff.Twain.DS.BitmapSource)
* Advanced Implementation
	* Processing a TWAIN operations (Triplets)
		* [OnProcessRequest](OnProcessRequest)
	* Capabilities
		* [OnCapabilityChanged](OnCapabilityChanged)
		* [OnCapabilityValueNeeded](OnCapabilityValueNeeded)
	* Image Layout
		* [DefaultImageLayout](DefaultImageLayout)
		* [CurrentImageLayout](CurrentImageLayout)
	* UI
		* [OnEnableDS](OnEnableDS)
		* [OnProcessEvent](OnProcessEvent)
		* [OnDisableDS](OnDisableDS)
		* [OnCloseDSReq](OnCloseDSReq)
	* The transfer is ready
		* [OnXferReady](OnXferReady)
	* Transferring
		* [OnImageNativeXfer](OnImageNativeXfer)
		* [OnImageMemXfer](OnImageMemXfer)
		* [OnSetupFileXfer](OnSetupFileXfer)
		* [OnImageFileXfer](OnImageFileXfer)
	* The end of the transfer
		* [OnEndXfer](OnEndXfer)
		* [OnResetXfer](OnResetXfer)
* Installation of the Saraff.Twain.DS
	* [Tree of directories](Tree-of-directories)
	* [How create a Windows Installer package (msi)](How-create-a-Windows-Installer-package-(msi))

_If you notice an error, please let me know about it._
