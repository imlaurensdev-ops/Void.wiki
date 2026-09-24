# About Void

Void is a Luau framework for building Roblox projects with a structured runtime.

## The problem

Roblox gives you Scripts and ModuleScripts, but as a project grows, you are responsible for deciding how everything is loaded, organized, connected, and executed.

This can lead to every project having its own architecture.

Void provides that architecture.

## What is different?

With normal Roblox scripting, you usually call functions and require modules directly:

```lua
local module = require(SomeModule)

module:Start()
```

Void adds a layer around this.

Systems can be defined as programs and managed by Void:

```lua
local program = void.program.new("Example")

program:bind(main)

exe.vdef.exe(program)
```

The goal is not to make calling a function harder.

The goal is to give Void control over **how systems are created, started, and managed**.

This allows Void to provide functionality around those systems instead of every project implementing it separately.

## Why use it?

Void is intended for projects where having a consistent runtime structure is useful.

It provides a common foundation for things such as:

* Program execution
* Services
* Runtime folders
* Client/server/shared structure
* System management
* Lifecycle handling

For a small Roblox project, you may not need Void.

For a larger project, Void can provide the structure around your code so you do not have to build that architecture yourself every time.

## In short

**Normal Luau gives you the building blocks. Void provides a system for organizing and managing those building blocks.**
