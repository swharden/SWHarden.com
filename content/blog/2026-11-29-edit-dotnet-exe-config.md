---
title: How to Modify Configuration in a .NET Executable without Recompiling
description: Storing configuration in a fixed-length string allows its values to be edited directly in the compiled file without requiring source code or recompiling.
Date: 2026-11-29 18:49:00
tags: ["csharp"]
---

**.NET Applications can load configuration from text files adjacent to the executable, but configuration in single-file apps is more challenging. This article describes a strategy for loading configuration from a fixed-length string that can be modified by editing the binary content of the file without requiring source code or recompiling.** The key strategy is to reserve a fixed-size region of memory by encoding config as JSON in a padded UTF-8 string. A binary file editor can modify the bytes in that string and the executable will run fine as long as the total size of the string remains the same, preserving the file offset. This strategy is demonstrated as a .NET Console application and also a .NET WinForm application.

## Theory of Operation

An ordinary C# string literal is not a dependable writable slot in an executable. 
* The compiler stores literals in managed metadata and code refers to them through instructions such as `ldstr`; that is different from the runtime `string` object in memory.
* The final published file may also be a bundle containing several components. [Microsoft's `ldstr` reference](https://learn.microsoft.com/dotnet/api/system.reflection.emit.opcodes.ldstr?view=net-10.0) describes the relationship between the instruction and a string stored in metadata.

Instead of hoping a source literal lands in a convenient place, I make the data region explicit. The demo uses the `<<CFG:BEGIN>>` as a begin marker, followed by a 1024 byte payload, then `<<CFG:END>>` as an end marker.

I prefer not to store the string as a `string` because C# stores strings in UTF-16 so they're not readily visible in a binary editor. Storing strings in a `ReadOnlySpan<byte>` and appending strings with `u8` causes them to be stored in the compiled executable as UTF-8, making the strings easily visible in binary editors. It also makes the start and end sequences easily locatable with a simple string search.

I wrap this functionality in a `static class` with `static readonly` configuration values, then have the initializer read the configuration string, parse the JSON between the markers, and assign values to the various class properties by reading those values out of the JSON document.

```csharp
public static class AppConfig
{
    public static readonly string Message;
    public static readonly double Scale;
    public static readonly int Count;
    public static readonly bool Enabled;

    private static ReadOnlySpan<byte> EditableString => """
        <<CFG:START>>
        {
            "Message": "Hello, World",
            "Scale": 3.14159,
            "Count": 42,
            "Enabled": true
        }
        ...spaces to pad to 1024 bytes... 
        <<CFG:END>>
        """u8;

    static AppConfig()
    {
        string json = Encoding.UTF8.GetString(EditableString)
            .Split("<<CFG:START>>").Last()
            .Split("<<CFG:END>>").First();

        using JsonDocument doc = JsonDocument.Parse(json);
        Message = doc.RootElement.GetProperty("Message").GetString()!;
        Scale = doc.RootElement.GetProperty("Scale").GetDouble();
        Count = doc.RootElement.GetProperty("Count").GetInt32();
        Enabled = doc.RootElement.GetProperty("Enabled").GetBoolean();
    }
}
```

## Markers vs. Offset as a Payload Locator

**Wrapping the string configuration payload with markers allows editors to locate the editable region** regardless of where it is in the compiled binary file. Hard-coding a file offset would work, but it would couple the program to one exact build, and the offset would have to be modified to account for new builds.

**Error checking is required for a robust implementation.** The reader or editor should confirm that there is exactly one begin marker and one end marker, that they are in the right order, and that the distance between them is the expected capacity. If the marker text might also appear in other content, a build-time check should catch that collision in the final executable. 

## Publishing Single-File .NET Apps

**This strategy can work with standard (EXE + DLL) or single-file (EXE only) .NET applications.** If a .NET is not a single file app, the string literal holding the configuration will be stored in a .DLL file named according to the assembly. 

```sh
dotnet publish myProject.csproj
    -c Release 
    -r win-x64 
    --self-contained false
    -p:PublishSingleFile=true
```

**Compiler options:** Enabling `PublishSingleFile` causes the entire build to be bundled into a single .EXE file. Setting `self-contained` to `false` prevents the entire .NET Runtime from being compiled into the executable, reducing the demo app's size from over 100 MB to about 100 kB.

## Limitations and Alternatives

**This strategy is not appropriate for embedding secrets or tamper-resistant settings.** A checksum can detect accidental corruption, but a malicious actor can edit the binary to change both the JSON and checksum. Authenticated builds can be achieved by signing them after modifying the binary content of the file. Modifying a digitally signed EXE invalidates its signature, signaling the file is not authentic.

**A .NET [embedded resource](https://learn.microsoft.com/dotnet/core/resources/manifest-file-names) could be used to store editable string data inside a compiled assembly.** The resource is effectively read-only at runtime. To change its values, you'd typically edit the source JSON and rebuild the app. In a single-file deployment, the assembly may be bundled into the published executable, but that still doesn't make the resource a convenient editable slot. Microsoft's resource documentation describes manifest resources as embedded in the assembly at compile time.

## Resources

* [SelfModifyingApp on GitHub](https://github.com/swharden/self-modifying-dotnet) - contains a simple console demo app and a more advanced WinForms demo app with post-publish initialization logic.
* [Create a single file for application deployment (.NET)](https://learn.microsoft.com/dotnet/core/deploying/single-file) - official documentation for bundling, compression, and single-file behavior.
* [`OpCodes.Ldstr` (.NET)](https://learn.microsoft.com/dotnet/api/system.reflection.emit.opcodes.ldstr?view=net-10.0) - describes how managed IL refers to string literals stored in metadata.
* [How MSBuild generates manifest file names](https://learn.microsoft.com/dotnet/core/resources/manifest-file-names) - documentation for .NET manifest resources as an alternative for read-only embedded data.
* [Self-modifying executables in Rust](https://blog.dend.ro/self-modifying-rust/) - a related example that updates data in a named executable section.