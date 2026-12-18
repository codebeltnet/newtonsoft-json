---
uid: Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json.JsonSerializationMvcOptionsSetup
example:
- *content
---

`JsonSerializationMvcOptionsSetup` inserts the Newtonsoft.Json input and output formatters into MVC options. Applications normally register it through `AddNewtonsoftJsonFormatters`; this example applies the setup directly to inspect the resulting options:

```csharp
using System;
using System.Linq;
using Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;

namespace Examples;

class JsonSerializationMvcOptionsSetupExample
{
    static void Main()
    {
        // Create formatter options
        var formatterOptions = new NewtonsoftJsonFormatterOptions
        {
            Settings = new JsonSerializerSettings
            {
                Formatting = Formatting.Indented,
                NullValueHandling = NullValueHandling.Ignore
            }
        };

        // Create MVC options
        var mvcOptions = new MvcOptions();

        // Create and apply the setup
        var setup = new JsonSerializationMvcOptionsSetup(
            Options.Create(formatterOptions)
        );

        // Configure MVC options with the formatters
        setup.Configure(mvcOptions);

        // Verify formatters were added
        Console.WriteLine($"Input formatters count: {mvcOptions.InputFormatters.Count}");
        Console.WriteLine($"Output formatters count: {mvcOptions.OutputFormatters.Count}");

        // Check if our formatters are present
        var hasInputFormatter = mvcOptions.InputFormatters.OfType<JsonSerializationInputFormatter>().Any();
        var hasOutputFormatter = mvcOptions.OutputFormatters.OfType<JsonSerializationOutputFormatter>().Any();

        Console.WriteLine($"Has JsonSerializationInputFormatter: {hasInputFormatter}");
        Console.WriteLine($"Has JsonSerializationOutputFormatter: {hasOutputFormatter}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="6efc2eef78dc85e66e17327b"><a href="~/run-actions/6efc2eef78dc85e66e17327b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/6efc2eef78dc85e66e17327b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

The setup automatically inserts both `JsonSerializationInputFormatter` and `JsonSerializationOutputFormatter` at the beginning of the MVC formatters collection, ensuring Newtonsoft.Json is the primary JSON handler for your application.
