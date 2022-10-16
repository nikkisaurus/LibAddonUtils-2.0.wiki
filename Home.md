## Embedding the library

**1. Create a folder called _Libs_ in your addon directory and copy _LibAddonUtils_ to this folder.**
You can also place LibAddonUtils in your main directory, but having your libraries separate can help keep things organized.

`ExampleAddon/Libs/LibAddonUtils`

**2. Create an XML file.**
`ExampleAddon/Libs/embeds.xml`

If you are using multiple libraries, you can call them in the same file. The paths to libraries you are including should be relative to the embeds file.

In this example, my embeds.xml is in the Libs folder with all of the libraries I want to load:

```
<Ui xmlns="http://www.blizzard.com/wow/ui/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.blizzard.com/wow/ui/ ..\FrameXML\UI.xsd">
    <Include file="LibAddonUtils\LibAddonUtils.xml"/>
</Ui>
```

**Note**: You don't have to use an XML file to load libraries. You may also call them directly in your TOC.

**3. Update your TOC.**

```
## Interface: 80200
## Title: ExampleAddon
## Notes: This addon does cool stuff!
## Author: Me
## Version: 1.0

Libs\embeds.xml

Core.lua
```

Always call libraries before your core addon files. Any files loaded before your embeds will not have access to the libraries.

If you would rather skip the XML, point to the library's XML file instead:

`Libs\LibAddonUtils\LibAddonUtils.xml`

**4. Create an addon object.**
In your core addon file, you need to create an object to reference LibAddonUtils. This library uses LibStub, so you can do that like this:

`local LibAddonUtils = LibStub("LibAddonUtils-1.0")`

You can now access any of this library's functions with this reference.

**LibStub is required to use this library.**