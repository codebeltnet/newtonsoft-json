---
uid: Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json.JsonSerializationOutputFormatter
example:
- *content
---

Register the Newtonsoft.Json MVC formatters and request a controller resource. The response uses the `JsonProperty` name configured on the model, demonstrating the output formatter's JSON.NET contract.

The metadata switch enables MVC model metadata in the file-based execution environment used by the run actions.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.AspNetCore.Mvc.Formatters.Newtonsoft.Json;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

namespace Examples;

public sealed class Order
{
    [JsonProperty("display_name")]
    public string Name { get; set; } = "Alice";
}

[Route("orders")]
public sealed class OrdersController : ControllerBase
{
    [HttpGet]
    public ActionResult<Order> Get() => new Order();
}

public class Program
{
    public static async Task Main()
    {
        AppContext.SetSwitch("Microsoft.AspNetCore.Mvc.ApiExplorer.IsEnhancedModelMetadataSupported", true);
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Services.AddControllers().AddNewtonsoftJsonFormatters();
        await using var app = builder.Build();
        app.MapControllers();
        var mvc = app.Services.GetRequiredService<IOptions<MvcOptions>>().Value;
        if (!mvc.OutputFormatters.OfType<JsonSerializationOutputFormatter>().Any())
        {
            throw new InvalidOperationException("Newtonsoft.Json output formatter is missing.");
        }
        await app.StartAsync();
        try
        {
            using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
            var body = await client.GetStringAsync("/orders");
            if ((string)JObject.Parse(body)["display_name"] != "Alice")
            {
                throw new InvalidOperationException("The response did not contain the expected JSON property.");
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
<div class="docfx-run-actions" data-example-id="6c4c5e65fe5df352bb606ff4"><a href="~/run-actions/6c4c5e65fe5df352bb606ff4/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/6c4c5e65fe5df352bb606ff4/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
