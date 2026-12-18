---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.ExceptionConverter
example:
- *content
---

`ExceptionConverter` serializes exceptions with configurable stack trace and data inclusion. This example constructs a converter and serializes an exception with an inner exception:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Newtonsoft.Json;

namespace Examples;

class Program
{
    static void Main()
    {
        // Create settings with exception converter
        var settings = new JsonSerializerSettings();
        settings.Converters.Add(new ExceptionConverter(includeStackTrace: true, includeData: true));

        try
        {
            // Simulate an exception with nested inner exception
            throw new InvalidOperationException("Outer exception occurred", 
                new ArgumentException("Inner exception message"));
        }
        catch (Exception ex)
        {
            // Serialize the exception to JSON
            var json = JsonConvert.SerializeObject(ex, settings);
            Console.WriteLine("Serialized Exception:");
            Console.WriteLine(json);
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="444f67ff0e3fd9ad1bc299bb"><a href="~/run-actions/444f67ff0e3fd9ad1bc299bb/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/444f67ff0e3fd9ad1bc299bb/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

The converter produces JSON output that captures the exception type, message, and optionally the stack trace and data dictionary.
