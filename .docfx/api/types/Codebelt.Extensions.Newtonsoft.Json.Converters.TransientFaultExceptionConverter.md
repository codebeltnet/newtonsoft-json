---
uid: Codebelt.Extensions.Newtonsoft.Json.Converters.TransientFaultExceptionConverter
example:
- *content
---

`TransientFaultExceptionConverter` delegates writing to a registered exception converter. This lower-level example constructs and registers the converter directly before the general exception converter; `AddTransientFaultExceptionConverter()` is also available for registration. It then serializes a transient fault with its underlying exception:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Cuemon.Reflection;
using Cuemon.Resilience;
using Newtonsoft.Json;

namespace Examples;

public class TransientFaultProgram
{
    public static void Main()
    {
        var settings = new JsonSerializerSettings();
        settings.Converters.Add(new TransientFaultExceptionConverter());
        settings.Converters.AddExceptionConverter(includeStackTrace: false, includeData: false);

        var signature = new MethodSignature("OrderService", "Load", Array.Empty<string>(), Array.Empty<object>());
        var evidence = new TransientFaultEvidence(3, TimeSpan.FromMilliseconds(100), TimeSpan.FromMilliseconds(300), TimeSpan.FromMilliseconds(50), signature);
        var fault = new TransientFaultException("Could not load the order", new TimeoutException("Connection timed out"), evidence);
        var json = JsonConvert.SerializeObject(fault, settings);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="764bfa8f40457c9305c83022"><a href="~/run-actions/764bfa8f40457c9305c83022/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/764bfa8f40457c9305c83022/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
