---
uid: Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json.JsonSerializerSettingsExtensions
example:
- *content
---

`Use<T>` creates and optionally configures a settings object of type `T`, then copies its supported settings onto the target. This example uses a settings type that indents output and omits null values:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json;
using Cuemon.Configuration;
using Newtonsoft.Json;

namespace Examples;

class CustomSettings : JsonSerializerSettings, IParameterObject
{
    public CustomSettings()
    {
        Formatting = Formatting.Indented;
        NullValueHandling = NullValueHandling.Ignore;
    }
}

class JsonSerializerSettingsExtensionsExample
{
    static void Main()
    {
        var targetSettings = new JsonSerializerSettings();
        
        // Use the Use<T> method to copy settings from CustomSettings to target
        targetSettings.Use<CustomSettings>();
        
        Console.WriteLine($"Target settings formatting: {targetSettings.Formatting}");
        Console.WriteLine(JsonConvert.SerializeObject(new { name = "Alice", note = (string)null }, targetSettings));
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="a155302a79aec640f9ff7ca3"><a href="~/run-actions/a155302a79aec640f9ff7ca3/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/a155302a79aec640f9ff7ca3/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json.JsonSerializerSettingsExtensions.Use
example:
- *content
---

`Use<T>` constructs a settings object of type `T`, applies the optional setup delegate, and copies its supported settings to the target. This example uses the resulting target settings to serialize an object:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json;
using Cuemon.Configuration;
using Newtonsoft.Json;

namespace Examples;

class CustomSettings : JsonSerializerSettings, IParameterObject
{
    public CustomSettings()
    {
        Formatting = Formatting.Indented;
        NullValueHandling = NullValueHandling.Ignore;
    }
}

class UseMethodExample
{
    static void Main()
    {
        var targetSettings = new JsonSerializerSettings();

        // Use the Use<T> method to copy settings from CustomSettings to target
        targetSettings.Use<CustomSettings>();

        Console.WriteLine(JsonConvert.SerializeObject(new { name = "Alice", note = (string)null }, targetSettings));
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="827d44a7eb360bd2ab981c2e"><a href="~/run-actions/827d44a7eb360bd2ab981c2e/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/827d44a7eb360bd2ab981c2e/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
