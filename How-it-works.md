# `std` - Standard

`std` contains the standard utilities provided by Void.

It provides functionality that is commonly needed when working with Void programs, such as program creation, execution, and I/O.

## `void`

`void` provides the program abstraction.

Instead of having execution logic directly tied to a Roblox Script, you can define a program with an explicit entry point and execute it through Void.

### Creating a program

```lua
local program = void.program.new("MyProgram")

program:bind(main)
```

`bind()` assigns the program's entry point.

The function passed to `bind()` is called when the program is executed.

```lua
local function main()
    print("Hello, world!")
end
```

A program can only have functions bound to it.

## `exe`

`exe` is responsible for executing functions and programs.

Void provides two execution methods:

### Function execution

```lua
exe.def.exe(function()
    print("Hello, world!")
end)
```

`exe.def.exe()` executes a function directly.

### Program execution

```lua
exe.vdef.exe(program)
```

`exe.vdef.exe()` executes a Void program and calls its bound entry point.

The distinction allows Void to treat a single function and a complete program as separate executable units.

## Why use this?

Void's program model provides an explicit boundary between **defining** a program and **executing** it.

This makes execution predictable and gives Void a foundation for managing larger systems built from multiple programs.


## `exe`

This is used for executing your function or bundle (binds).

We have 2 types of executions:

`exe.def.exe(<function>)`
for default (function) execution, and

`exe.vdef.exe(<program>)`
for executing programs, instead of a single function.

**wip**


