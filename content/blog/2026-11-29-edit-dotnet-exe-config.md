---
title: Modify Configuration in a .NET Executable without Recompiling
description: Storing configuration in a fixed-length whitespace-padded JSON string allows values to be edited directly in the compiled file without requiring source code or recompiling.
Date: 2026-11-29 18:49:00
tags: ["csharp"]
---

**This article describes a strategy for designing single-file .NET applications that load configuration from a fixed-length string that can be modified by editing the binary content of the file without requiring source code or recompiling.** The key strategy is to reserve a fixed-size region of memory by encoding config as JSON in a padded UTF-8 string. A binary file editor can modify the bytes in that string and the executable will run fine as long as the total size of the string remains the same, preserving the file offset. This strategy is demonstrated as a .NET Console application and also a .NET WinForm application.

## Theory of Operation

An ordinary C# string literal is not a dependable writable slot in an executable. 
* The compiler stores literals in managed metadata and code refers to them through instructions such as `ldstr`; that is different from the runtime `string` object in memory.
* The final published file may also be a bundle containing several components. [Microsoft's `ldstr` reference](https://learn.microsoft.com/dotnet/api/system.reflection.emit.opcodes.ldstr?view=net-10.0) describes the relationship between the instruction and a string stored in metadata.

Instead of hoping a source literal lands in a convenient place, I make the data region explicit. The demo uses the `<<CFG:BEGIN>>` as a begin marker, followed by a 1024 byte payload, then `<<CFG:END>>` as an end marker.

<a href="https://swharden.com/static/2026/11/29/hex.png">
<img src="https://swharden.com/static/2026/11/29/hex.png">
</a>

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

**The strategy works with the console demo's ordinary assembly output and with the WinForms demo's single-file publish.** In an ordinary build, the console demo's marker-delimited literal is in the app's managed assembly, typically the `.dll`; edit that file rather than assuming the apphost `.exe` contains it. The WinForms demo instead initializes the published single-file `.exe` with its payload after publish.

```sh
dotnet publish myProject.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true
```

`PublishSingleFile` bundles the app's managed assemblies into one executable. With `--self-contained false`, the .NET runtime is not bundled, so the target computer must have the matching runtime installed. For the WinForms example, that means the .NET 10 Desktop Runtime. This is why the framework-dependent demo is much smaller than a self-contained publish; the exact output size depends on the app and publish settings. Self-contained single-file publishing can include the runtime, but produces a much larger file.

## Limitations and Alternatives

**This strategy is not appropriate for embedding secrets or tamper-resistant settings.** A checksum can detect accidental corruption, but a malicious actor can edit the binary to change both the JSON and checksum. Authenticated builds can be achieved by signing them after modifying the binary content of the file. Modifying a digitally signed EXE invalidates its signature, signaling the file is not authentic.

**The fixed-size payload also means the replacement JSON must fit in the reserved space.** The length that matters is the encoded byte count, not the number of visible characters: UTF-8 characters outside ASCII can use multiple bytes. An editor should reject a payload that is too large instead of overwriting the end marker or other bytes. Keeping the start and end markers intact and checking that the JSON parses are useful safeguards, but they do not prove that the rest of the executable is unchanged.

**There are also deployment tradeoffs.** Each configured copy of the application becomes a distinct binary, which can complicate updates, file hashes, and troubleshooting. If the program itself needs to save changing state, editing the running executable is a separate problem: operating systems commonly prevent replacing an executable while it is in use, so a process may need to write a temporary copy and arrange for replacement after exit. For ordinary user preferences or values that change often, a sidecar JSON file, environment variables, or the platform's normal application settings store is usually easier to inspect, back up, and update.

**A .NET [embedded resource](https://learn.microsoft.com/dotnet/core/resources/manifest-file-names) is another way to package configuration with an assembly, but it is not the same editable byte region.** In the repository's `ConsoleDemoApp2` example, the string is authored in a `.resx` XML file and compiled into a manifest resource. The application reads it through the generated resource accessor. Change the `.resx` source and rebuild to update it; do not expect the compiled resource to appear as a plain UTF-8 string that can be safely changed with the marker editor.

**Another option is to append a data file to the executable and have the application locate and read that appended region.** This avoids reserving a fixed-length string inside the compiled image, but requires a reliable format for locating and validating the appended data. The [ember project for Go](https://github.com/maja42/ember) demonstrates this approach by attaching files to an already-built executable and storing their offsets in a table of contents. It is an interesting comparison, although it targets Go and is not a drop-in solution for .NET.

## Resources

* [SelfModifyingApp on GitHub](https://github.com/swharden/self-modifying-dotnet) - contains simple console apps that demonstrate the core issues described here (storing configuration strings in a static class or as .NET resources) and a more advanced WinForms demo app with post-publish initialization logic.
* [Create a single file for application deployment](https://learn.microsoft.com/dotnet/core/deploying/single-file) - official documentation for bundling, compression, and single-file behavior.
* [OpCodes.Ldstr](https://learn.microsoft.com/dotnet/api/system.reflection.emit.opcodes.ldstr?view=net-10.0) - official docs describing how managed IL refers to string literals stored in metadata.
* [How MSBuild generates manifest file names](https://learn.microsoft.com/dotnet/core/resources/manifest-file-names) - documentation for .NET manifest resources as an alternative for read-only embedded data.
* [Self-modifying executables in Rust](https://blog.dend.ro/self-modifying-rust/) - demonstrates storing a run counter in a named executable section and updating a copied binary between runs.
* [A Go executable with appended attachments](https://github.com/maja42/ember) - demonstrates adding and reading files appended to a compiled executable, without reserving a fixed-size region in its original contents.
* [How to store large amounts of data in a program](https://developers.redhat.com/blog/2019/07/05/how-to-store-large-amounts-of-data-in-a-program) - explains embedding a separate data section in an ELF executable and replacing it with `objcopy`, including why replacement data must keep the same size.
* [FileSquish](https://github.com/Nitro70/FileSquish) - a .NET self-extracting archive example that appends compressed data to a stub executable and reads it back from the file footer.
* [Appacker](https://github.com/SerGreen/Appacker) - a Windows portable application packer that appends application files to a wrapper EXE and can repack changes, including settings, after the application closes.
