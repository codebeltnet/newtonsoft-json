---
uid: Codebelt.Extensions.Newtonsoft.Json.JsonSerializerSettingsExtensions
example:
- *content
---
The following example applies custom serializer settings to the default JSON serialization options.

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json;
using Newtonsoft.Json;

namespace Examples;

class JsonSerializerSettingsExtensionsExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings
        {
            NullValueHandling = NullValueHandling.Ignore,
            Formatting = Formatting.Indented
        };

        settings.ApplyToDefaultSettings();
        Console.WriteLine("Custom settings applied to defaults");

        var obj = new { name = "Test", value = (string)null };
        var json = JsonConvert.SerializeObject(obj);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="dba3e26576f8730bec7e9e6b"><a href="~/run-actions/dba3e26576f8730bec7e9e6b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/dba3e26576f8730bec7e9e6b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.JsonSerializerSettingsExtensions.ApplyToDefaultSettings
example:
- *content
---

`ApplyToDefaultSettings` replaces the process-wide `JsonConvert.DefaultSettings` delegate with one that returns the supplied settings instance. This example applies a date format and default-value handling, then serializes an object through `JsonConvert`:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        var settings = new JsonSerializerSettings
        {
            DateFormatString = "yyyy-MM-dd",
            DefaultValueHandling = DefaultValueHandling.Ignore
        };

        settings.ApplyToDefaultSettings();
        var value = new { date = new DateTime(2026, 1, 2), count = 0 };
        Console.WriteLine(JsonConvert.SerializeObject(value));
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="d94587afa5e093ef2478c267"><a href="~/run-actions/d94587afa5e093ef2478c267/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/d94587afa5e093ef2478c267/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
