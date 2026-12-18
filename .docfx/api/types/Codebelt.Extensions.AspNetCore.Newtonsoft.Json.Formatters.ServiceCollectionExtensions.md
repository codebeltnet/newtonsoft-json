---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters.ServiceCollectionExtensions
example:
- *content
---

`ServiceCollectionExtensions` configures `NewtonsoftJsonFormatterOptions` through the options system and registers an exception response formatter. The first example creates a service collection, configures serializer settings and resolves their values through `IOptions<NewtonsoftJsonFormatterOptions>`. The second starts an HTTP host with fault descriptor options and middleware, then checks the response to a failing request.

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;
using Microsoft.Extensions.Options;

namespace Examples;

class AddNewtonsoftJsonFormatterOptionsExample
{
    static void Main()
    {
        var services = new ServiceCollection();

        // Register JSON formatter options with custom configuration
        services.AddNewtonsoftJsonFormatterOptions(options =>
        {
            options.Settings.Formatting = Formatting.Indented;
            options.Settings.NullValueHandling = NullValueHandling.Ignore;
            options.Settings.ContractResolver = new CamelCasePropertyNamesContractResolver();
            options.SynchronizeWithJsonConvert = true;
        });

        using var serviceProvider = services.BuildServiceProvider();
        var formatterOptions = serviceProvider.GetRequiredService<IOptions<NewtonsoftJsonFormatterOptions>>().Value;
        
        Console.WriteLine("Newtonsoft.Json formatter options registered");
        Console.WriteLine($"Formatting: {formatterOptions.Settings.Formatting}");
        Console.WriteLine($"NullValueHandling: {formatterOptions.Settings.NullValueHandling}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="75045fc0b130167c9d7d5c72"><a href="~/run-actions/75045fc0b130167c9d7d5c72/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/75045fc0b130167c9d7d5c72/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

### Adding Exception Response Formatter

Register the response formatter alongside fault descriptor options and exception middleware. This example starts a local host, makes a failing request and checks the JSON response:

```csharp
using System;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters;
using Cuemon.AspNetCore.Diagnostics;
using Cuemon.Extensions.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json.Linq;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Services.AddFaultDescriptorOptions(options => options.FaultDescriptor = PreferredFaultDescriptor.FaultDetails);
        builder.Services.AddNewtonsoftJsonExceptionResponseFormatter();
        await using var app = builder.Build();
        app.UseFaultDescriptorExceptionHandler();
        app.MapGet("/fail", () => { throw new InvalidOperationException("Order failed"); });

        await app.StartAsync();
        try
        {
            using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
            client.DefaultRequestHeaders.Accept.ParseAdd("application/json");
            using var response = await client.GetAsync("/fail");
            var body = await response.Content.ReadAsStringAsync();
            if (response.StatusCode != HttpStatusCode.InternalServerError || (string)JObject.Parse(body)["error"]?["code"] != "InternalServerError")
            {
                throw new InvalidOperationException($"Unexpected response: {response.StatusCode} {body}");
            }
            Console.WriteLine(body);
        }
        finally
        {
            await app.StopAsync();
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7c5bdd1a20df6363eae75ba6"><a href="~/run-actions/7c5bdd1a20df6363eae75ba6/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7c5bdd1a20df6363eae75ba6/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

These extension methods streamline the setup of JSON serialization and exception handling in ASP.NET Core applications by providing fluent, chainable configuration methods that integrate with the built-in dependency injection system.

---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters.ServiceCollectionExtensions.AddNewtonsoftJsonFormatterOptions
example:
- *content
---

`AddNewtonsoftJsonFormatterOptions` registers configuration for `IOptions<NewtonsoftJsonFormatterOptions>`. Add it to the service collection before building the provider, then resolve the options value where a consumer needs it. This example checks the configured formatting and null handling after registration:

```csharp
using System;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;
using Codebelt.Extensions.Newtonsoft.Json.Formatters;
using Microsoft.Extensions.Options;

namespace Examples;

class AddNewtonsoftJsonFormatterOptionsMethodExample
{
    static void Main()
    {
        var services = new ServiceCollection();

        // Register JSON formatter options with custom configuration
        services.AddNewtonsoftJsonFormatterOptions(options =>
        {
            options.Settings.Formatting = Formatting.Indented;
            options.Settings.NullValueHandling = NullValueHandling.Ignore;
            options.Settings.ContractResolver = new CamelCasePropertyNamesContractResolver();
            options.SynchronizeWithJsonConvert = true;
        });

        using var serviceProvider = services.BuildServiceProvider();
        var configured = serviceProvider.GetRequiredService<IOptions<NewtonsoftJsonFormatterOptions>>().Value;
        Console.WriteLine($"Formatting: {configured.Settings.Formatting}; Null values: {configured.Settings.NullValueHandling}");
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ae27ff160a83d68f4e6d12df"><a href="~/run-actions/ae27ff160a83d68f4e6d12df/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ae27ff160a83d68f4e6d12df/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters.ServiceCollectionExtensions.AddNewtonsoftJsonExceptionResponseFormatter
example:
- *content
---

Register the formatter with fault descriptor options and exception middleware. The request below returns a JSON fault response:

```csharp
using System;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.AspNetCore.Newtonsoft.Json.Formatters;
using Cuemon.AspNetCore.Diagnostics;
using Cuemon.Extensions.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json.Linq;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Services.AddFaultDescriptorOptions(options => options.FaultDescriptor = PreferredFaultDescriptor.FaultDetails);
        builder.Services.AddNewtonsoftJsonExceptionResponseFormatter();
        await using var app = builder.Build();
        app.UseFaultDescriptorExceptionHandler();
        app.MapGet("/fail", () => { throw new InvalidOperationException("Order failed"); });

        await app.StartAsync();
        try
        {
            using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
            client.DefaultRequestHeaders.Accept.ParseAdd("application/json");
            using var response = await client.GetAsync("/fail");
            var body = await response.Content.ReadAsStringAsync();
            if (response.StatusCode != HttpStatusCode.InternalServerError || (string)JObject.Parse(body)["error"]?["code"] != "InternalServerError")
            {
                throw new InvalidOperationException($"Unexpected response: {response.StatusCode} {body}");
            }
            Console.WriteLine(body);
        }
        finally
        {
            await app.StopAsync();
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="38f39f790b8bd9dfaae20bee"><a href="~/run-actions/38f39f790b8bd9dfaae20bee/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/38f39f790b8bd9dfaae20bee/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

