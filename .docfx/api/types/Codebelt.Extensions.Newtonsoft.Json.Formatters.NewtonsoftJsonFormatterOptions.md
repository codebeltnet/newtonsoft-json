---
uid: Codebelt.Extensions.Newtonsoft.Json.Formatters.NewtonsoftJsonFormatterOptions
example:
- *content
---

`NewtonsoftJsonFormatterOptions` groups mutable serializer settings, supported media types and sensitivity settings for a formatter. Configure it before constructing the formatter. This example applies camel-case naming and omits null values:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using Cuemon.Diagnostics;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;

namespace MyApplication
{
    public class OptionsConfigProgram
    {
        public static void Main()
        {
            var options = new NewtonsoftJsonFormatterOptions();

            // Configure JSON serialization settings
            options.Settings.Formatting = Formatting.Indented;
            options.Settings.NullValueHandling = NullValueHandling.Ignore;
            options.Settings.MissingMemberHandling = MissingMemberHandling.Ignore;
            options.Settings.ContractResolver = new CamelCasePropertyNamesContractResolver();

            // Configure sensitivity for error responses
            options.SensitivityDetails = FaultSensitivityDetails.StackTrace | FaultSensitivityDetails.Data;

            var formatter = new NewtonsoftJsonFormatter(options);
            using var stream = formatter.Serialize(new { DisplayName = "Alice", Note = (string)null }, typeof(object));
            using var reader = new System.IO.StreamReader(stream);
            Console.WriteLine(reader.ReadToEnd());
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="1eb2cd80defff35bfe56d09a"><a href="~/run-actions/1eb2cd80defff35bfe56d09a/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/1eb2cd80defff35bfe56d09a/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Customizing Media Types

`SupportedMediaTypes` holds the media types available to integrations that use these options. This example replaces the list with three media types, including a vendor-specific type:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using System.Collections.Generic;
using System.Net.Http.Headers;

namespace MyApplication
{
    public class MediaTypeProgram
    {
        public static void Main()
        {
            var options = new NewtonsoftJsonFormatterOptions();

            // Default media types are application/json, text/json, and application/problem+json
            // Customize if needed
            options.SupportedMediaTypes = new List<MediaTypeHeaderValue>
            {
                new MediaTypeHeaderValue("application/json"),
                new MediaTypeHeaderValue("application/vnd.api+json"),
                new MediaTypeHeaderValue("text/json")
            };

            var formatter = new NewtonsoftJsonFormatter(options);
            Console.WriteLine($"Configured {options.SupportedMediaTypes.Count} media types");

            foreach (var mediaType in options.SupportedMediaTypes)
            {
                Console.WriteLine($"  - {mediaType.MediaType}");
            }
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="c5a16e3b8bd416324b97fd25"><a href="~/run-actions/c5a16e3b8bd416324b97fd25/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/c5a16e3b8bd416324b97fd25/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Exception Handling with Converters

The formatter registers exception converters using `SensitivityDetails` during construction. This example enables stack trace and data inclusion, then serializes an exception with a data value. The exception has not been thrown, so it has no stack trace to include:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Converters;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using Cuemon.Diagnostics;

namespace MyApplication
{
    public class ExceptionHandlingProgram
    {
        public static void Main()
        {
            var options = new NewtonsoftJsonFormatterOptions();

            // Configure for detailed exception information
            options.SensitivityDetails = FaultSensitivityDetails.StackTrace 
                | FaultSensitivityDetails.Data;

            var formatter = new NewtonsoftJsonFormatter(options);
            var error = new InvalidOperationException("Order failed");
            error.Data["OrderId"] = 42;
            using var stream = formatter.Serialize(error, typeof(Exception));
            using var reader = new System.IO.StreamReader(stream);
            Console.WriteLine(reader.ReadToEnd());
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="96689dc7f2f3710fb0ae2c08"><a href="~/run-actions/96689dc7f2f3710fb0ae2c08/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/96689dc7f2f3710fb0ae2c08/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Synchronizing with JsonConvert

Setting `SynchronizeWithJsonConvert` causes the formatter constructor to assign its settings to `JsonConvert.DefaultSettings`, affecting subsequent operations that use those defaults. This example configures the formatter and serializes through `JsonConvert`:

```csharp
using System;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using Newtonsoft.Json;

namespace MyApplication
{
    public class JsonConvertSyncProgram
    {
        public static void Main()
        {
            var options = new NewtonsoftJsonFormatterOptions();

            options.Settings.Formatting = Formatting.Indented;
            options.Settings.NullValueHandling = NullValueHandling.Ignore;

            // Enable synchronization with JsonConvert.DefaultSettings
            options.SynchronizeWithJsonConvert = true;

            var formatter = new NewtonsoftJsonFormatter(options);

            // Now JsonConvert.SerializeObject will use the configured settings
            var testObject = new { test = "value", nullable = (string)null };
            var json = JsonConvert.SerializeObject(testObject);
            Console.WriteLine(json);
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ede70c4ecf0ccd7052fcbef2"><a href="~/run-actions/ede70c4ecf0ccd7052fcbef2/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ede70c4ecf0ccd7052fcbef2/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

The `NewtonsoftJsonFormatterOptions` class implements `IExceptionDescriptorOptions`, `IContentNegotiation`, and `IValidatableParameterObject`, providing comprehensive validation and configuration capabilities. The default configuration includes reasonable defaults for JSON formatting, null value handling, date parsing, and a set of commonly-used converters.
