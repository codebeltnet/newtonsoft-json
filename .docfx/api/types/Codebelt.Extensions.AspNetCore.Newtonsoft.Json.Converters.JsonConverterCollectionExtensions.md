---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions
example:
- *content
---

`JsonConverterCollectionExtensions` registers converters for `HttpExceptionDescriptor`, `ProblemDetails`, and `StringValues`. Create a `JsonSerializerSettings` instance, add the converter that matches the value, and pass those settings to JSON.NET. The first example serializes a descriptor with a correlation ID; subsequent examples write a problem and a collection of header values.

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters;
using Cuemon.AspNetCore.Diagnostics;
using Cuemon.Diagnostics;
using Newtonsoft.Json;

namespace Examples;

class HttpExceptionDescriptorConverterExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Add HTTP exception descriptor converter with custom sensitivity settings
        settings.Converters.AddHttpExceptionDescriptorConverter(setup =>
        {
            setup.SensitivityDetails = FaultSensitivityDetails.StackTrace | FaultSensitivityDetails.Data;
        });

        var descriptor = new HttpExceptionDescriptor(new InvalidOperationException("Order failed"), message: "The order could not be processed.") { CorrelationId = "request-123" };
        Console.WriteLine(JsonConvert.SerializeObject(descriptor, settings));
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="87ad6e2eda79b8b44146d997"><a href="~/run-actions/87ad6e2eda79b8b44146d997/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/87ad6e2eda79b8b44146d997/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Adding a Problem Details Converter

The following example demonstrates adding a converter for `ProblemDetails` responses:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters;
using Microsoft.AspNetCore.Mvc;
using Newtonsoft.Json;

namespace Examples;

class ProblemDetailsConverterExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Add problem details converter for RFC 7807 responses
        settings.Converters.AddProblemDetailsConverter();

        var problemDetails = new ProblemDetails
        {
            Type = "https://example.com/errors/validation-failed",
            Title = "One or more validation errors occurred.",
            Status = 422,
            Detail = "The request body contains invalid data."
        };

        var json = JsonConvert.SerializeObject(problemDetails, settings);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="fda5d4553412b13a9a0d904f"><a href="~/run-actions/fda5d4553412b13a9a0d904f/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/fda5d4553412b13a9a0d904f/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Adding a StringValues Converter

The following example demonstrates adding a converter for `StringValues` (HTTP header values):

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters;
using Microsoft.Extensions.Primitives;
using Newtonsoft.Json;

namespace Examples;

class StringValuesConverterExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Add StringValues converter for serializing HTTP header collections
        settings.Converters.AddStringValuesConverter();

        var headerValues = new StringValues(new[] { "application/json", "text/plain" });

        var json = JsonConvert.SerializeObject(headerValues, settings);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="bcda07e98b575025b0590391"><a href="~/run-actions/bcda07e98b575025b0590391/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/bcda07e98b575025b0590391/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

These extension methods enable seamless JSON serialization of ASP.NET Core framework types and improve error response handling with standardized problem details format.

---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddHttpExceptionDescriptorConverter
example:
- *content
---

`AddHttpExceptionDescriptorConverter` registers a converter for `HttpExceptionDescriptor`. It writes the descriptor's status and optional request identifiers alongside its error details. This example serializes a descriptor with a correlation ID:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters;
using Cuemon.AspNetCore.Diagnostics;
using Cuemon.Diagnostics;
using Newtonsoft.Json;

namespace Examples;

class AddHttpExceptionDescriptorConverterExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Add HTTP exception descriptor converter with custom sensitivity settings
        settings.Converters.AddHttpExceptionDescriptorConverter(setup =>
        {
            setup.SensitivityDetails = FaultSensitivityDetails.StackTrace | FaultSensitivityDetails.Data;
        });

        var descriptor = new HttpExceptionDescriptor(new InvalidOperationException("Order failed"), message: "The order could not be processed.") { CorrelationId = "request-123" };
        Console.WriteLine(JsonConvert.SerializeObject(descriptor, settings));
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="2432f14b65031defbb9e8043"><a href="~/run-actions/2432f14b65031defbb9e8043/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/2432f14b65031defbb9e8043/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddProblemDetailsConverter
example:
- *content
---

`AddProblemDetailsConverter` writes non-null problem detail fields and extension values using the serializer's naming strategy. This example serializes a validation problem:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters;
using Microsoft.AspNetCore.Mvc;
using Newtonsoft.Json;

namespace Examples;

class AddProblemDetailsConverterExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Add problem details converter for RFC 7807 responses
        settings.Converters.AddProblemDetailsConverter();

        var problemDetails = new ProblemDetails
        {
            Type = "https://example.com/errors/validation-failed",
            Title = "One or more validation errors occurred.",
            Status = 422,
            Detail = "The request body contains invalid data."
        };

        var json = JsonConvert.SerializeObject(problemDetails, settings);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="03bb0c0ca6fbaf1d84b6e6f4"><a href="~/run-actions/03bb0c0ca6fbaf1d84b6e6f4/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/03bb0c0ca6fbaf1d84b6e6f4/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters.JsonConverterCollectionExtensions.AddStringValuesConverter
example:
- *content
---

`AddStringValuesConverter` writes multiple values as an array and a single value as a string. This example serializes two header values:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Converters;
using Microsoft.Extensions.Primitives;
using Newtonsoft.Json;

namespace Examples;

class AddStringValuesConverterExample
{
    static void Main()
    {
        var settings = new JsonSerializerSettings();

        // Add StringValues converter for serializing HTTP header collections
        settings.Converters.AddStringValuesConverter();

        var headerValues = new StringValues(new[] { "application/json", "text/plain" });

        var json = JsonConvert.SerializeObject(headerValues, settings);
        Console.WriteLine(json);
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ef485816a8bba6341b1d596a"><a href="~/run-actions/ef485816a8bba6341b1d596a/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ef485816a8bba6341b1d596a/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
