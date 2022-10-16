**_LibStub is required and included within this library._**

## Embedding the library

**1. Create a folder called _Libs_ in your addon directory and copy _LibAddonUtils-2.0_ to this folder.**
You can also place LibAddonUtils-2.0 in your main directory, but having your libraries separate can help keep things organized.

`ExampleAddon/Libs/LibAddonUtils-2.0`

**2. (Optional) Create an XML file.**

`ExampleAddon/libs.xml`

If you are using multiple libraries, you can call them in the same file. The paths to libraries you are including should be relative to the embeds file.

In this example, my libs.xml is in the root folder:

```xml
<Ui xmlns="http://www.blizzard.com/wow/ui/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.blizzard.com/wow/ui/ ..\FrameXML\UI.xsd">
    <Include file="Libs\LibAddonUtils-2.0\LibAddonUtils-2.0.lua"/>
</Ui>
```

**Note**: You don't have to use an XML file to load libraries. You may also call them directly in your TOC.

**3. Update your TOC.**

```
## Interface: 100002
## Title: ExampleAddon
## Notes: This addon does cool stuff!
## Author: Me
## Version: 1.0

Libs\embeds.xml
Core.lua
```

Always call libraries before your core addon files. Any files loaded before your embeds will not have access to the libraries.

If you would rather skip the XML, point to the library's lua file instead:

```
Libs\LibAddonUtils\LibAddonUtils-2.0.lua
Core.lua
```

**4. Create an addon object.**
In your core addon file, you need to create an object to reference LibAddonUtils. This library uses LibStub, so you can do that like this:

`local lib = LibStub("LibAddonUtils-2.0")`

You can now access any of this library's functions with this reference.
