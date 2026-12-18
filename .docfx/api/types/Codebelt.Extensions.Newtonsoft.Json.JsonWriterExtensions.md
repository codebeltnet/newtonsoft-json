---
uid: Codebelt.Extensions.Newtonsoft.Json.JsonWriterExtensions
example:
- *content
---
The following example demonstrates writing JSON objects and property names using extension methods.

```csharp
using System;
using System.IO;
using Codebelt.Extensions.Newtonsoft.Json;
using Newtonsoft.Json;

namespace Examples;

class JsonWriterExtensionsExample
{
    static void Main()
    {
        using var sw = new StringWriter();
        using var jw = new JsonTextWriter(sw);
        var serializer = JsonSerializer.Create();

        jw.WriteStartObject();
        jw.WritePropertyName("user");
        jw.WriteStartObject();
        jw.WritePropertyName("name");
        jw.WriteValue("Alice");
        jw.WriteEndObject();
        
        jw.WritePropertyName("metadata", serializer);
        var metadataObject = new { version = "1.0", timestamp = new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc) };
        jw.WriteObject(metadataObject, serializer);
        
        jw.WriteEndObject();

        Console.WriteLine(sw.ToString());
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="1825da7ae80c2393668d6fbe"><a href="~/run-actions/1825da7ae80c2393668d6fbe/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/1825da7ae80c2393668d6fbe/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.JsonWriterExtensions.WriteObject
example:
- *content
---

Building JSON documents programmatically with `JsonWriter` often requires creating nested objects and writing properties with values that are themselves objects or complex types. The base `JsonWriter` API requires manual calls to `WriteStartObject`, `WritePropertyName`, and `WriteEndObject` for each nested level, leading to verbose, error-prone code with a high risk of mismatched braces. The `WriteObject` extension method provides a convenient shorthand that accepts an anonymous object, ExpandoObject, or other object, automatically serializes it, and writes it to the current JSON writer in a single statement. This dramatically simplifies nested object creation and reduces bracket-matching errors in large JSON construction workflows. This example demonstrates writing a nested object as a single property value:

```csharp
using System;
using System.IO;
using Codebelt.Extensions.Newtonsoft.Json;
using Newtonsoft.Json;

namespace Examples;

class WriteObjectExample
{
    static void Main()
    {
        using var sw = new StringWriter();
        using var jw = new JsonTextWriter(sw);

        // Create a serializer for the WriteObject call
        var serializer = JsonSerializer.Create();

        jw.WriteStartObject();
        jw.WritePropertyName("status");
        jw.WriteValue("active");
        jw.WritePropertyName("metadata");
        
        // Call WriteObject extension to write a nested object
        var metadataObject = new { version = "1.0", timestamp = new DateTime(2026, 1, 1, 0, 0, 0, DateTimeKind.Utc) };
        jw.WriteObject(metadataObject, serializer);
        
        jw.WriteEndObject();

        Console.WriteLine($"Written nested object: {sw.ToString()}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="6f393410033776674eb5ff41"><a href="~/run-actions/6f393410033776674eb5ff41/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/6f393410033776674eb5ff41/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Newtonsoft.Json.JsonWriterExtensions.WritePropertyName
example:
- *content
---

The `WritePropertyName` extension applies the serializer's naming strategy before writing a property name. Pass `escape: true` when the name needs escaping. This example applies a camel-case strategy:

```csharp
using System;
using System.IO;
using Codebelt.Extensions.Newtonsoft.Json;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;

namespace Examples;

class WritePropertyNameExample
{
    static void Main()
    {
        using var sw = new StringWriter();
        using var jw = new JsonTextWriter(sw);
        var serializer = JsonSerializer.Create(new JsonSerializerSettings
        {
            ContractResolver = new DefaultContractResolver { NamingStrategy = new CamelCaseNamingStrategy() }
        });

        jw.WriteStartObject();
        jw.WritePropertyName("DisplayName", serializer, escape: true);
        jw.WriteValue("value");
        jw.WriteEndObject();

        Console.WriteLine($"Property written: {sw.ToString()}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="8b4a3d91d0d11a8f9f0dc1d0"><a href="~/run-actions/8b4a3d91d0d11a8f9f0dc1d0/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/8b4a3d91d0d11a8f9f0dc1d0/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
