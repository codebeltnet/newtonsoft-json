---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.StringFlagsEnumConverter
example:
- *content
---

The `StringFlagsEnumConverter` serializes `[Flags]` enum values as JSON arrays of names, including when a single flag is set. This example constructs a converter with a camel-case naming strategy and serializes multiple permissions and a single permission:

```csharp
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;
using System;

namespace MyApplication
{
    [Flags]
    public enum FilePermissions
    {
        None = 0,
        Read = 1,
        Write = 2,
        Execute = 4,
        Delete = 8
    }

    public class FileAccessConfig
    {
        public string FileName { get; set; }
        public FilePermissions Permissions { get; set; }
    }

    public class FlagsEnumProgram
    {
        public static void Main()
        {
            // Create settings with StringFlagsEnumConverter
            var settings = new JsonSerializerSettings();
            settings.Converters.Add(new StringFlagsEnumConverter(new CamelCaseNamingStrategy()));

            // Serialize multiple flags combined
            var config = new FileAccessConfig
            {
                FileName = "document.txt",
                Permissions = FilePermissions.Read | FilePermissions.Write | FilePermissions.Delete
            };

            var json = JsonConvert.SerializeObject(config, settings);
            Console.WriteLine("Serialized with Flags as Array:");
            Console.WriteLine(json);
            Console.WriteLine();

            // Serialize single flag
            var readOnly = new FileAccessConfig
            {
                FileName = "readonly.txt",
                Permissions = FilePermissions.Read
            };

            var jsonSingle = JsonConvert.SerializeObject(readOnly, settings);
            Console.WriteLine("Serialized with Single Flag:");
            Console.WriteLine(jsonSingle);
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="b2cffdedd622ac352f4bb7c7"><a href="~/run-actions/b2cffdedd622ac352f4bb7c7/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/b2cffdedd622ac352f4bb7c7/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

The converter produces the following JSON output:

```json
{
  "FileName": "document.txt",
  "Permissions": ["read", "write", "delete"]
}
```

For a single flag:

```json
{
  "FileName": "readonly.txt",
  "Permissions": ["read"]
}
```

The converter is selected for enumerations marked with `[Flags]`; other enum types use the serializer's other available converters or default behavior.
