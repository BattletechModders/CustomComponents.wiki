## Setup

0. Download and instal BTML and ModTek [here](https://github.com/Mpstark/ModTek/wiki/The-Drop-Dead-Simple-Guide-to-Installing-BTML-&-ModTek-&-ModTek-mods)
1. Download lib and unpack it to Battletech mod folder
2. Add reference to Mods/CustomComponents/CustomComponents.dll in your project
3. Add dependency for Modtek in your mod.json at  `"DependsOn": [ "CustomComponents" ],`
4. Register your Custom classes to loader using `CustomComponents.Registry.RegisterSimpleCustomComponents(Assembly.GetExecutingAssembly())`

## Creating new CustomComponent
